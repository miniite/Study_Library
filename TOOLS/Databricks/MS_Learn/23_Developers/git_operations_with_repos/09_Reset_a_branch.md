---
id: "TOOLS/Databricks/MS_Learn/23_Developers/git_operations_with_repos/09_Reset_a_branch"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage Git folders - Reset a branch

[← Resolve merge conflicts](<08_Resolve_merge_conflicts.md>) · [Configure sparse checkout mode →](<10_Configure_sparse_checkout_mode.md>) · section 9/10 of [Create and manage Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Learn how to create and manage Databricks Git folders, including cloning repositories, branching, committing, pushing, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos](https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Perform a Git reset from the Git folders UI. This operation is equivalent to `git reset --hard` combined with `git push --force`.

Git reset replaces the branch contents and history with the most recent state of another branch. You can use this when edits conflict with the upstream branch, and you don't mind losing those edits when you reset to the upstream branch. [Read more about `git reset --hard`](https://git-scm.com/docs/git-reset#Documentation/git-reset.txt---hard).

### Reset to a remote branch

With `git reset` in this scenario:

- You reset your selected branch (for example, `feature_a`) to a different branch (for example, `main`).
- You also reset the upstream (remote) branch `feature_a` to main.

Important

When you reset, you lose all uncommitted and committed changes in both the local and remote version of the branch.

To reset a branch to a remote branch:

1. In the Git folders UI from the **Branch** menu, choose the branch you want to reset.
2. Select **Reset** from the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu.

   ![Git reset operation on the kebab menu.](<../../_media/reset_local_branch_9a8e37_6067d5.png>)
3. Select the branch to reset and click **Run Git Reset**.
