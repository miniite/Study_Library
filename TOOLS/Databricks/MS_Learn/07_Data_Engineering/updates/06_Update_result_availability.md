---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/updates/06_Update_result_availability"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/updates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a pipeline update - Update result availability

[← Check a pipeline for errors without waiting for tables to update](<05_Check_a_pipeline_for_errors_withou.md>) · [Update run behavior →](<07_Update_run_behavior.md>) · section 6/7 of [Run a pipeline update](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - A Lakeflow pipeline update starts compute, validates source code, and refreshes tables. Trigger updates manually, on a schedule, or programmatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/updates](https://learn.microsoft.com/en-us/azure/databricks/ldp/updates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Whether an update's results appear in the UI depends on the update type and two conditions:

- **Retention window**: How long finished updates are kept. Pipelines retain 60 days of past updates.
- **Most recent update**: Whether the update is the latest one started for the pipeline.

The following table shows when each update type is available:

| Update type | Available in the UI while | Removed from the UI when |
| --- | --- | --- |
| Regular update | It is within the retention window, or it is still active (has not finished). An active update stays available even if it started before the retention window. | It has finished and is older than the retention window. |
| Dry run | It is the pipeline's most recent update. | Any later update starts, whether another dry run or a regular update. |

In all cases, an update's events remain in the [event log](<../monitor_event_logs/_index.md>) after its results are no longer shown in the UI.
