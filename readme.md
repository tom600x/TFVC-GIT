# Selective TFVC-to-Git migration

## Recommendation

Use `git-tf` to deep-clone a selected set of TFVC branch paths into separate local repositories, assemble them into one Git repository, reconstruct proven branch ancestry, convert oversized historical blobs to Git LFS, validate, and push to a new empty Azure Repos Git repository.

This avoids the Azure DevOps automatic TFVC import and does not migrate unrelated TFVC branches.

## Example branch mapping

Select the main source path and only the additional branches you need. For example:

| TFVC path | Git branch |
|---|---|
| `$/MyProject/Main` | `main` |
| `$/MyProject/Releases/Release-1` | `release/1` |
| `$/MyProject/Releases/Release-2` | `release/2` |

These are illustrative paths, not configuration defaults. Before running the migration, update `migration-config.psd1` for your environment:

- `CollectionUrl`: your Azure DevOps organization or TFVC collection URL.
- `GitTfPath`: the installed `git-tf.cmd` launcher.
- `WorkRoot` and `OutputRepository`: local working and destination repository directories.
- `Main`: the primary TFVC path and its target Git branch name.
- `Branches`: only the additional TFVC paths and Git branch names to migrate, ordered oldest to newest.
- `DestinationUrl`: the clone URL of the new empty Azure Repos Git repository.

The number of branches is configurable; the three-path mapping above is only an example.

## Why the branches are not simply fetched together

`git-tf clone --deep` creates one Git history for one TFVC path. Independent clones therefore have unrelated root commits even when the TFVC folders were created as branches.

The assembly phase handles this conservatively:

1. It imports each release history without importing conflicting `TFS_C*` tags.
2. It reads the TFVC changeset number from the `TFS_C*` tags created by `git-tf --tag`.
3. It finds an earlier commit on an already-connected branch whose complete tree exactly matches the imported branch's initial tree.
4. It recreates the imported root with that proven parent and rebases the remaining commits.
5. It stops if no exact tree match exists. It never guesses ancestry.

Process branches oldest to newest in `migration-config.psd1`. This allows a later branch to match a branch point on an earlier imported branch if that is its actual TFVC lineage. Every resulting branch shares history with `main` through its proven branch point.

## Prerequisites

- 64-bit Git for Windows.
- Git LFS.
- A Java runtime installed. The script refreshes its process `PATH` from the current machine and user environment variables before checking Java, which handles terminals opened before Java was installed.
- TFVC read permission for all selected paths and their histories.
- Enough local free space for all selected TFVC clones, the assembled repository, rewrite temporary space, and working trees. Plan for at least three times the combined estimated source size, preferably more.
- A new empty Azure Repos Git repository.
- A stable machine and network connection. Deep clones can take many hours.

Set `GitTfPath` in `migration-config.psd1` to the installed launcher, for example `C:\tools\git-tf\git-tf.cmd`.

## Azure DevOps PAT permissions

### Use separate, short-lived credentials for each phase

Create organization-scoped Azure DevOps PATs with the least permissions that work for your environment:

| PAT scope | Access | Required for |
|---|---|---|
| **Code** | **Read** | Starting scope for reading TFVC source and history; verify with a disposable deep clone |
| **Code** | **Read & write** | Pushing branches, tags, and LFS objects to the destination Git repository |

Some migrations using the legacy `git-tf 2.0.3` client have encountered warnings such as:

```text
The contents for the item <TFVC path> could not be downloaded because you
either lack read permissions or the item was destroyed.
```

This warning can reflect permissions or unavailable historical content; it does not by itself establish the cause. In one migration, the same items downloaded successfully with a **Full access** PAT. That observation is not a universal requirement for other repositories. Investigate path permissions, historical item availability, and client compatibility before requesting broader scopes.

Create each PAT for only your source or destination Azure DevOps organization. Give it the shortest practical expiration, store it only in an approved secret manager or credential store, and revoke it when its phase is complete.

### If broader clone permissions are required

If an approved compatibility test establishes that the legacy client requires a **Full access** PAT, restrict its use to cloning:

| Phase | PAT scope |
|---|---|
| `Clone` | Approved **Full access** PAT only if required; short-lived and revoked after all selected clones finish |
| `Push` | **Code: Read & write** |

The local `Assemble`, `Lfs`, and `Validate` phases do not contact Azure DevOps and do not require a PAT.

Test the chosen scopes against a disposable deep clone. Listing TFVC items alone is insufficient; a successful deep clone must also download every historical file revision.

### Account and repository permissions

A PAT cannot grant permissions that its owner does not already have. The identity creating the PAT must also have:

- **TFVC:** `Read` permission on every selected path and its history, including any parent paths needed to resolve branch ancestry.
- **Destination Git repository:** `Read`, `Contribute`, `Create branch`, and `Create tag`.

Repository creation permission is needed only by the person who manually creates the empty destination repository. It is not needed by the migration script.

Do not put a PAT in `migration-config.psd1`, the repository, a script argument, or a Git remote URL. Let `git-tf` and Git prompt for credentials or use Windows Git Credential Manager. When a username is required for PAT authentication, use the Azure DevOps user name and enter the PAT as the password.

## Runbook

After updating `migration-config.psd1`, run from a 64-bit PowerShell prompt. Replace the example directory with your local checkout of these migration tools:

```powershell
Set-Location C:\work\TfvcToGitMigration

.\Invoke-TfvcToGitMigration.ps1 -Phase Preflight
.\Invoke-TfvcToGitMigration.ps1 -Phase Clone
.\Invoke-TfvcToGitMigration.ps1 -Phase Assemble
.\Invoke-TfvcToGitMigration.ps1 -Phase Lfs
.\Invoke-TfvcToGitMigration.ps1 -Phase Validate
```

Deep history is enabled by default and is required to reconstruct the real branch points. A non-deep clone is useful only for quickly testing authentication, path access, and current-file retrieval:

```powershell
.\Invoke-TfvcToGitMigration.ps1 -Phase Clone -DeepClone:$false
```

The Assemble phase rejects snapshot-only clones because they do not contain the historical branch snapshots.

Clones run sequentially by default. After credentials are cached and a sequential authentication test succeeds, run up to two or three independent deep clones concurrently:

```powershell
.\Invoke-TfvcToGitMigration.ps1 -Phase Clone -MaxParallelClones 2
```

Parallel cloning preserves the same history and branch-point reconstruction; it only reduces wall-clock time when the TFVC service, network, CPU, and disk can sustain concurrent work. Start with `2`. Using `3` can be faster on a well-provisioned machine, but can also be slower or less reliable if TFVC throttles requests or the disk/network is saturated. Background clone jobs cannot respond reliably to interactive credential prompts.

Each source clone is kept under `WorkRoot`. A completion marker records whether it contains deep history or only a current snapshot and is written only after the clone has valid TFVC metadata. The Clone phase skips compatible repositories with that marker, so a later failure does not repeat earlier clones and an interrupted clone is never mistaken for a completed one. Use `-ForceReclone` only when an incomplete clone must be discarded or a snapshot-only test clone must be replaced with deep history.

After validation:

1. Create a new empty Git repository in Azure DevOps. Do not initialize it with a README.
2. Put its clone URL in `DestinationUrl` in `migration-config.psd1`.
3. Run:

```powershell
.\Invoke-TfvcToGitMigration.ps1 -Phase Push
```

Branches are pushed separately. Git LFS objects are pushed explicitly after the branches.

## Large-file handling

Azure Repos recommends files no larger than 100 MB and limits a command-line push to 5 GB of normal Git objects. The script uses a 95-MB safety threshold:

```powershell
git lfs migrate import --everything --above=95MB
```

Run this only after all branches are assembled. It rewrites commits across every branch and tag, so all commit IDs change. Do not publish or base new work on the temporary repository before this phase is complete.

Git LFS solves oversized-blob problems, but it is not a substitute for removing generated outputs, installers, database backups, and dependency caches. Review the `git lfs migrate info` output before accepting the migration. If those files should not be versioned at all, stop and define a history-cleaning policy before the LFS phase.

## Cutover

1. Announce a TFVC freeze window.
2. Complete a rehearsal migration and record total duration, repository size, LFS size, and any authentication prompts.
3. At the start of final cutover, prevent TFVC check-ins to all selected paths.
4. Remove the rehearsal `WorkRoot` or point `WorkRoot` and `OutputRepository` to a fresh final location.
5. Repeat Clone through Validate.
6. Push to the empty destination.
7. Set `main` as the Azure Repos default branch.
8. Apply branch policies and permissions.
9. Have owners compare branch tips and build each supported release.
10. Keep TFVC read-only for an agreed retention period.

## Acceptance checks

- Exactly the configured local branches exist, with no unrelated TFVC branches imported.
- Every release branch has a merge base with `main` at its proven branch point.
- Every assembled branch tip matched its source clone before the LFS rewrite.
- `git fsck --full` and `git lfs fsck` pass.
- No blob above the configured threshold remains outside LFS.
- Azure DevOps shows all branches and LFS files can be checked out on a clean test clone.
- The application builds from each supported branch.

## Important limitations

- Git commit IDs cannot match TFVC changeset IDs. Namespaced tags such as `tfvc/main/TFS_C12345` retain TFVC changeset traceability without collisions between independently cloned branches.
- TFVC branch/merge relationships are not represented automatically by independent `git-tf` clones. The script reconstructs only ancestry proven by identical trees.
- TFVC labels, shelvesets, gated builds, permissions, and branch policies require separate decisions; this workflow migrates source history.
- If a branch's initial tree has no exact match, investigate its true TFVC parent or changes made during branching. Do not use an arbitrary Git parent merely to force a connected graph.

## References

- [Import and migrate repositories from TFVC to Git](https://learn.microsoft.com/azure/devops/repos/git/import-from-tfvc)
- [Git limits in Azure Repos](https://learn.microsoft.com/azure/devops/repos/git/limits)
- [Manage large files in Git](https://learn.microsoft.com/azure/devops/repos/git/manage-large-files)
- [Use personal access tokens in Azure DevOps](https://learn.microsoft.com/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate)
- [Set Git repository permissions](https://learn.microsoft.com/azure/devops/repos/git/set-git-repository-permissions)
- [Set TFVC repository permissions](https://learn.microsoft.com/azure/devops/repos/tfvc/set-tfvc-repository-permissions)

## Azure VM recommendations

Deep TFVC clones can be the longest phase because `git-tf clone --deep` downloads every historical revision. Running the migration on a Windows VM close to the Azure DevOps organization's data region can reduce dependence on the local internet connection and may improve clone and push throughput.

Recommended starting configuration:

- **Region:** Choose a region close to the Azure DevOps organization's data location.
- **VM:** An 8-vCPU compute-optimized VM, such as `Standard_F8s_v2`, or a current equivalent with strong single-core performance and adequate network bandwidth.
- **Memory:** At least 16 GB; 32 GB provides more headroom for assembly, LFS migration, and validation.
- **Storage:** A dedicated Premium SSD v2 or Premium SSD data disk. Put both `WorkRoot` and `OutputRepository` on this disk rather than Azure Files, a network share, or the VM's temporary disk.
- **Capacity:** Free space of at least three times the combined estimated source size; five times is safer while the source clones, assembled repository, Git rewrite data, and LFS objects coexist.
- **Security:** Use an approved secret store or Git Credential Manager for short-lived credentials, restrict VM access, enable disk encryption, and revoke clone credentials immediately after cloning.

More CPU cores alone may not shorten the Clone phase substantially because the script clones each TFVC path sequentially by default. Network throughput, TFVC service response time, changeset count, and disk performance are likely to be more important. The local `Assemble`, `Lfs`, and `Validate` phases benefit primarily from fast storage and, to a lesser extent, CPU performance.

Before final cutover, run a rehearsal and record the duration of each phase separately. Start with the recommended VM size, then resize only if Azure metrics show sustained CPU, disk, or network saturation. Keep the work disk until validation and the clean-clone acceptance check have passed, then securely remove the migration data and deallocate the VM to stop compute charges.
