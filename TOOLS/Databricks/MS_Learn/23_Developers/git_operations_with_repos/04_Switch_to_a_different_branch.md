---
id: "TOOLS/Databricks/MS_Learn/23_Developers/git_operations_with_repos/04_Switch_to_a_different_branch"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage Git folders - Switch to a different branch

[← Access the Git dialog](<03_Access_the_Git_dialog.md>) · [Commit and push changes →](<05_Commit_and_push_changes.md>) · section 4/10 of [Create and manage Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Learn how to create and manage Databricks Git folders, including cloning repositories, branching, committing, pushing, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos](https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To check out a different branch, use the branch dropdown in the Git dialog:

![Git dialog switch to different branch](<../../_media/git_repos_switch_branch_dialog_6efa4a_83176e.png>)

Uncommitted changes on the current branch carry over and show as uncommitted changes on the new branch, if the uncommitted changes don't conflict with code on the new branch. Discard the changes before or after branch switches if you don't intend to carry over the uncommitted changes.

The local version of a branch can remain present in the associated Git folder for up to 30 days after you delete the remote branch. To completely remove a local branch in a Git folder, delete the repository.

Important

Switching branches might delete workspace assets when the new branch doesn't contain these assets. Switching back to the current branch recreates the deleted assets with new IDs and URLs. This change can't be reversed.

If you shared or bookmarked assets from a Git folder, verify the asset exists on the new branch before switching.
