---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/multi_file_editor/08_Data_previews"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop and debug ETL pipelines with the Lakeflow Pipelines Editor - Data previews

[← Pipeline graph](<07_Pipeline_graph.md>) · [Execution insights →](<09_Execution_insights.md>) · section 8/13 of [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/13)** - Develop and debug pipelines in the Lakeflow Pipelines Editor, an IDE with a multi-file code editor, pipeline graph, data previews, and selective execution.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor](https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The data preview section shows sample data for a selected table.

You see a preview of the table's data when you click a node in the pipeline graph. To navigate to the data preview of a different table directly in the bottom panel, select **Back to graph** or click a different node if you have the pipeline graph open in a separate tab.

Alternatively, go to the **Tables** section and click **View data preview** ![LDP View Data Preview Icon](<../../_media/dlt_view_data_preview_icon_de162c_692be7.png>). If you have chosen a table, click **All tables** to return to all tables.

When you preview the table data, you can filter or sort the data in-place. If you want to do more complex analysis, you can use or create a notebook in the **Explorations** folder (assuming that you kept the default folder structure). By default, source code in this folder is not run during a pipeline update, so you can create queries without affecting the pipeline output.
