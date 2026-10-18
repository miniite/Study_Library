---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_branches/06_Create_and_manage_branches_Reset_b"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage branches - Create and manage branches - Reset branch from parent

[← Create and manage branches - Update branch settings](<05_Create_and_manage_branches_Update.md>) · [Create and manage branches - Delete a branch →](<07_Create_and_manage_branches_Delete.md>) · section 6/8 of [Manage branches](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Create and manage branches in Lakebase Postgres projects for development, testing, and production environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can reset a branch to instantly update it with the latest schema and data from its parent branch. This helps you recover from issues, start on new feature development, or keep the different branches in your environment in sync.

#### Example scenario

When working with branches, you might find yourself in a situation where you need to update your working branch to the latest data from your parent branch.

For example, let's say you have two child branches `staging` and `development` forked from your `production` branch. You've been working on the `development` branch and find it's now too far out of date with `production`.

You have no schema changes in `development` to consider or preserve; you just want a quick refresh of the data. You can perform a clean, instant reset to the latest data from the parent in a single operation, saving you the complication of manually creating and restoring branches.

#### How Reset from parent works

When you reset a branch to its parent, the data and schema is completely replaced with the latest data and schema from its parent.

**Key points:**

- You can only reset a branch to the latest data from its parent. Point-in-time resets based on timestamp are possible using [point-in-time restore](<../point_in_time_restore.md>), a similar feature with some differences: point-in-time restore creates a new branch and is intended more for data recovery than development workflow.
- This reset is a complete overwrite, not a refresh or a merge. Any local changes made to the child branch are lost during this reset.
- Existing connections are temporarily interrupted during the reset. However, your connection details don't change. All connections are re-established as soon as the reset is done.
- Root branches (like your project's `production` branch) can't be reset because they have no parent branch to reset to.

#### Reset a branch from its parent

To reset a branch to its parent:

1. Navigate to your project's **Branches** page in the Lakebase App.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) menu next to the branch you want to reset and select **Reset from parent**.
3. Confirm the reset operation.

![Branch reset from parent](<../../_media/reset_from_parent_67b25e_49d712.png>)

Note

If the branch has child branches of its own, resetting is blocked. You must delete the child branches first before you can reset the parent branch.
