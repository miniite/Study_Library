---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/schedule_refreshes/05_Select_a_performance_mode_for_sche"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schedule refreshes - Select a performance mode for scheduled refreshes

[← Get notifications for scheduled refreshes](<04_Get_notifications_for_scheduled_re.md>) · [overview ↑](<_index.md>) · section 5/5 of [Schedule refreshes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Schedule refreshes for standalone materialized views and streaming tables by time, on upstream updates with `TRIGGER ON UPDATE`, or through a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The serverless compute used by the pipeline runs in **Performance-optimized mode** when run through the UI.

For pipelines [scheduled](#schedule) in the SQL definition, you can select the serverless compute performance mode using the **Performance optimized** setting in Catalog Explorer. When this setting is disabled (the default), the pipeline uses standard performance mode. Standard performance mode is designed to reduce costs for workloads where a slightly higher launch latency is acceptable. Serverless workloads using standard performance mode typically start within four to six minutes after being triggered, depending on compute availability and optimized scheduling.

When Performance optimized is enabled, your pipeline is optimized for performance, resulting in faster startup and execution for time-sensitive workloads.

Both modes use the same SKU, but standard performance mode consumes fewer DBUs, reflecting lower compute usage.

Important

Modifying the performance mode for scheduled refreshes is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Workspace admins can control access to this feature from the **Previews** page by opting into the *System-Managed Job for Materialized Views & Streaming Tables* preview. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

By default, pipelines use the performance-optimized mode when run interactively in the UI, the job's **Performance optimized** setting when scheduled with a [SQL task](#sql-task), and the standard mode when [scheduled](#schedule). To set the compute mode for pipelines scheduled by a `SCHEDULE` clause in the definition, edit the schedule in the Catalog Explorer:

1. Open the dataset in Catalog Explorer.
2. On the **Overview** tab, under **Refresh schedule**, click ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) to edit the schedule you want to modify.
3. Check **Performance optimized** to use the performance-optimized mode on future scheduled refreshes.
