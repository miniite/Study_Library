---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/schedule_refreshes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schedule refreshes

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes)

<!-- explainer:start -->
> **From Microsoft Learn** - Schedule refreshes for standalone materialized views and streaming tables by time, on upstream updates with `TRIGGER ON UPDATE`, or through a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can manually refresh a standalone materialized view or streaming table when you know that the source tables have been updated. However, you can also set a schedule for refreshes, either by time, when source tables update, or through orchestration.

You can also create [notifications](#notifications) and set the [performance mode](#performance-mode) for your scheduled refreshes.

## Sections (read in order)

1. [Create a schedule](<01_Create_a_schedule.md>)
2. [Track the status of a refresh](<02_Track_the_status_of_a_refresh.md>)
3. [Timeouts for refreshes](<03_Timeouts_for_refreshes.md>)
4. [Get notifications for scheduled refreshes](<04_Get_notifications_for_scheduled_re.md>)
5. [Select a performance mode for scheduled refreshes](<05_Select_a_performance_mode_for_sche.md>)
