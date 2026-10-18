---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/schedule_refreshes/04_Get_notifications_for_scheduled_re"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schedule refreshes - Get notifications for scheduled refreshes

[← Timeouts for refreshes](<03_Timeouts_for_refreshes.md>) · [Select a performance mode for scheduled refreshes →](<05_Select_a_performance_mode_for_sche.md>) · section 4/5 of [Schedule refreshes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Schedule refreshes for standalone materialized views and streaming tables by time, on upstream updates with `TRIGGER ON UPDATE`, or through a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

The notifications for DDL scheduled refreshes feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Workspace admins can control access to this feature from the **Previews** page by opting into the *System-Managed Job for Materialized Views & Streaming Tables* preview. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

When you create a schedule for your pipeline, you can edit it to get notifications. There are multiple ways to schedule pipelines, and getting notifications depends on which of these methods you choose:

- **Scheduled with a job**: To get notifications from a SQL task in Lakeflow Jobs, edit the task and add notifications. See [SQL task for jobs](<../../07_Data_Engineering/sql.md>).

  You have a wide range of options for the notifications to received, and how to receive them. See [Add notifications on a job](<../../07_Data_Engineering/notifications.md>)
- **Scheduled with a `SCHEDULE` clause**: To get notifications from a pipeline that is scheduled by a `SCHEDULE` clause in the SQL definition, edit it in the [Catalog Explorer](<../../06_Data_guides/catalog_explorer.md>):

  1. Open the dataset in Catalog Explorer.
  2. On the **Overview** tab, under **Refresh schedule**, click ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) to edit the schedule you want to receive notifications for.
  3. Under **More options**, add or modify notifications.

     You have the option to get notified via email on start, success, or failure of the scheduled refresh. By default, the owner is notified on failure only.

     The email includes a link that takes you the run history for the system managed job that orchestrates your schedule. See [View the history of runs for a scheduled refresh](#view-history-scheduled).
