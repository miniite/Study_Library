---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/point_in_time_restore"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/point-in-time-restore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Point-in-time restore

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/point-in-time-restore)

<!-- explainer:start -->
> **From Microsoft Learn** - Restore your data to a point in time within your restore window.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/point-in-time-restore](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/point-in-time-restore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can restore from any point in time within your project's restore window. This restore option allows you to quickly recover from an accidental data loss or modification such as an unintended deletion or schema change.

## When to use point-in-time restore

Point-in-time restore is best for unexpected events like data loss, unintended deletions, or accidental schema changes. Use this method when you need to quickly restore to a specific moment in time to recover from recent issues.

## Perform a restore operation

To perform a restore operation:

1. In the Lakebase App, navigate to your project and select **Backup & Restore** from the sidebar.
2. Under **Restore from history**, select your source branch and choose a restore point using the date & time picker. Optionally, click **Preview data** to verify the branch state before proceeding.

   ![Restore from history UI showing source branch and point-in-time picker.](<../_media/pitr_ui_def2c7_d694fc.png>)
3. Click **Restore**, review the confirmation details, then click **Restore**.

## What happens after a restore?

When you perform a point-in-time restore, Lakebase creates a new [root branch](<branches/01_How_branches_work.md#how-branches-work>) with your data as it existed at the selected moment. Here's what happens:

- **A new root branch is created** containing your data from the specified point in time.
- **Your original branch remains unchanged** and continues to operate normally.
- **Existing connections continue working** with your original branch without interruption.

The restored branch is created as a root branch, which means you can configure snapshot schedules and other root-branch features on it. Projects have a [maximum of 3 root branches](<manage_projects.md#limits>), so you may need to delete unused root branches before performing additional restores.

If you want to use the restored data, update your application connection configuration to point to the new branch.

This approach allows you to safely recover data without disrupting active operations on your original branch.

## Configure your restore window

Lakebase retains a history of changes for root branches in your project. This history enables point-in-time restore for recovering lost data, [querying data at a point in time](<point_in_time_branching.md>) for investigating data issues, and [branching from past states](<manage_branches/_index.md>) for development workflows.

You can configure the restore window from 2 days up to 30 days, with a default of 7 days. The restore window defines how far back you can restore. Note that:

- Extending the restore window increases your storage
- The restore window setting affects all branches in your project

To configure the restore window for a project:

1. Navigate to your project in the Lakebase App and select **Settings** on the **Project dashboard**.
2. Select **History window** and use the slider to set the history window length from 2 days up to 30 days.

![History window settings in Lakebase project settings showing a slider to configure the restore window length from 2 days to 30 days.](<../_media/history_window_b155d5_2b2dcb.png>)

## Restore details

This section outlines key details about point-in-time restore.

- [Creates a new branch, not in-place modification](#new-branch-creation)
- [All databases on a branch are restored](#postgres-databases)
- [Connections remain unchanged](#connection-behavior)

### Creates a new branch, not in-place modification

Point-in-time restore creates a new branch containing your data from the specified point in time. This is *not* an in-place modification of your existing branch. The new branch contains a complete copy of all data and schema as they existed at the restore point. Your original branch remains unchanged and continues operating normally with all its current data.

### Restores apply to all Postgres databases

Each branch is an instance of Postgres. A Postgres instance can have more than one database. Keep this in mind when performing point-in-time restores. For example, if you want to recover lost data in a given database and you create a new branch from a point in time before the data loss occurred, the new branch includes *all* Postgres databases from that point in time, not just the one you're troubleshooting.

### Connections remain unchanged

Point-in-time restore does not affect existing connections to your original branch. Since the restore creates a new branch rather than modifying your existing branch, all applications and connections continue to work with your original branch without any interruption. To use the restored data, you must manually update your application connection configuration to point to the new branch.
