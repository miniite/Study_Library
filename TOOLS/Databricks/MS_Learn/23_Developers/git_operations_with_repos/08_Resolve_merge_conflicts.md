---
id: "TOOLS/Databricks/MS_Learn/23_Developers/git_operations_with_repos/08_Resolve_merge_conflicts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage Git folders - Resolve merge conflicts

[← Collaborate in Git folders](<07_Collaborate_in_Git_folders.md>) · [Reset a branch →](<09_Reset_a_branch.md>) · section 8/10 of [Create and manage Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Learn how to create and manage Databricks Git folders, including cloning repositories, branching, committing, pushing, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos](https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Merge conflicts occur when Git can't automatically reconcile changes to the same lines of a file from different sources, such as during a pull, rebase, or merge operation.

To resolve a merge conflict, use the Git folders UI which displays conflicting files and resolution options.

- Manually edit the file to choose which changes to keep.
- Select **Keep all current changes** or **Take all incoming changes** to accept one version entirely.
- Abort the operation and discard conflicting changes to try again.



### Manually resolve conflicts

Manual conflict resolution lets you determine which conflicting lines to accept. Edit the file contents directly to resolve the conflicts.



To resolve the conflict, select the code lines you want to preserve and delete everything else, including the Git merge conflict markers. When you're done, select **Mark As Resolved**.

If you made the wrong choices when resolving merge conflicts, click **Abort** to abort the process and undo everything. Once all conflicts are resolved, click **Continue Merge** or **Continue Rebase** to resolve the conflict and complete the operation.

## Rebase a branch

The rebase function in Azure Databricks Git folders uses `git rebase` to integrate changes from one branch into another by reapplying your commits on top of the target branch, creating a linear history.

To rebase a branch on another branch, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu and select **Rebase**, then select the target branch.

- After the rebase, Git folders run `git commit` and `git push --force` to update the remote repo.
- Rebase rewrites commit history, which can cause versioning issues for collaborators working in the same repo.
