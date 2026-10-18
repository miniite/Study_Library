---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/multi_file_editor/09_Execution_insights"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop and debug ETL pipelines with the Lakeflow Pipelines Editor - Execution insights

[← Data previews](<08_Data_previews.md>) · [Pipeline configuration →](<10_Pipeline_configuration.md>) · section 9/13 of [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/13)** - Develop and debug pipelines in the Lakeflow Pipelines Editor, an IDE with a multi-file code editor, pipeline graph, data previews, and selective execution.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor](https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can see the table execution insights about the latest pipeline update in the panels at the editor's bottom.

| Panel | Description |
| --- | --- |
| Tables | Lists all tables with their statuses and metrics. If you select one table, you see the metrics and performance for that table and a tab for the data preview. For materialized views, the **Incrementalization** column shows how the table was or would be refreshed and surfaces incrementalization insights. See [Incrementalization insights](<../incremental_refresh/06_Incrementalization_insights.md#incrementalization-insights>). |
| Performance | Query history and profiles for all flows in this pipeline. You can access execution metrics and detailed query plans during and after execution. See [Access query history for pipelines](<../query_history.md>) for more information. |
| Issues panel | Click the panel for a simplified view of errors, warnings, and insights for the pipeline. Click an entry to see more details, then navigate to the place in the code where the error occurred. If the error is in a file other than the one currently displayed, this redirects you to the file where the error is. Click **View details** to see the corresponding event log entry for complete details. Click **View logs** to see the complete event log. Click **Diagnose error** to debug the issue with Sparkle genie code icon. Genie Code. Code-affixed error indicators are shown for errors associated with a specific part of the code. To get more details, click the **error** icon or hover over the red line. A pop-up with more information appears. You can then click **Quick fix** to reveal a set of actions to troubleshoot the error. |
| Event log | All events triggered during the last pipeline run. Click **View logs** or any entry in the issues tray. |
