---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/updates/05_Check_a_pipeline_for_errors_withou"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/updates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a pipeline update - Check a pipeline for errors without waiting for tables to update

[← Start a pipeline update to clear selective streaming flows' checkpoints](<04_Start_a_pipeline_update_to_clear_s.md>) · [Update result availability →](<06_Update_result_availability.md>) · section 5/7 of [Run a pipeline update](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - A Lakeflow pipeline update starts compute, validates source code, and refreshes tables. Trigger updates manually, on a schedule, or programmatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/updates](https://learn.microsoft.com/en-us/azure/databricks/ldp/updates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

The pipeline `Dry run` feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

To check whether a pipeline's source code is valid without running a full update, use a *dry run*. A dry run resolves the definitions of datasets and flows defined in the pipeline but does not materialize or publish any datasets. Errors found during the dry run, such as incorrect table or column names, are reported in the UI.

To start a dry run, click ![Blue Down Caret](<../../_media/down_caret_blue_c2ce77_1e0295.png>) on the pipeline details page next to **Start** and click **Dry run**.

After the dry run is complete, any errors and [incrementalization insights](<../incremental_refresh/06_Incrementalization_insights.md#incrementalization-insights>) are shown in the event tray in the bottom panel. Clicking the event tray displays any issues found in the bottom panel. Additionally, the event log shows events related only to the dry run, and no metrics are displayed in the pipeline graph. If errors or insights are found, details are available in the event log.

You can view dry run results in the UI only while the dry run is your pipeline's most recent update. Select it in the [update history](<../monitoring_ui/_index.md>) to view the results. For how long each update type remains available in the UI, see [update result availability](#update-visibility).
