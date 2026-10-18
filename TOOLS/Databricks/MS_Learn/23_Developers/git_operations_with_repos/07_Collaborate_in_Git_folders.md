---
id: "TOOLS/Databricks/MS_Learn/23_Developers/git_operations_with_repos/07_Collaborate_in_Git_folders"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage Git folders - Collaborate in Git folders

[← Author in a Git folder while acting as a role](<06_Author_in_a_Git_folder_while_actin.md>) · [Resolve merge conflicts →](<08_Resolve_merge_conflicts.md>) · section 7/10 of [Create and manage Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Learn how to create and manage Databricks Git folders, including cloning repositories, branching, committing, pushing, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos](https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks Git folders behave as embedded Git clients in your workspace, letting you collaborate through Git-based source control and versioning. For effective team collaboration:

- Each team member has their own Git folder mapped to the remote Git repository, where they work in their own development branch.
- Only one user performs Git operations on each Git folder. Multiple users performing Git operations on the same folder can cause branch management issues, such as one user unintentionally switching branches for everyone.

To share your Git folder configuration with a collaborator:

1. Click **Share**.
2. Click **Copy link to create Git folder**.
3. Send the URL to your collaborator.
4. When your collaborator opens the URL, they see a dialog pre-populated with your Git folder configuration.
5. They click **Create Git folder** to clone the repository into their own workspace under their current working folder.

## Merge branches

The merge function in Azure Databricks Git folders uses `git merge` to combine the commit history from one branch into another. For Git beginners, Databricks recommends using merge instead of rebase because it doesn't require force pushing and doesn't rewrite commit history.

To merge one branch into another, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu and select **Merge**.

- If there's a merge conflict, resolve it in the Git folders UI.
- If there's no conflict, the merge pushes to the remote Git repo using `git push`.
