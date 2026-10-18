---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/multi_file_editor/07_Pipeline_graph"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop and debug ETL pipelines with the Lakeflow Pipelines Editor - Pipeline graph

[← Run pipeline code](<06_Run_pipeline_code.md>) · [Data previews →](<08_Data_previews.md>) · section 7/13 of [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/13)** - Develop and debug pipelines in the Lakeflow Pipelines Editor, an IDE with a multi-file code editor, pipeline graph, data previews, and selective execution.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor](https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you have run or validated all source code files in the pipeline, you see the *pipeline graph*, also called the directed acyclic graph (DAG). The graph shows the table dependency graph. Each node has different states along the pipeline lifecycle, such as validated, running, or error.

![The pipeline graph showing table dependencies and lifecycle states in the Lakeflow Pipelines Editor.](<../../_media/dlt_multi_file_editor_dag_400d0b_04e3b1.png>)

1. **Pipeline graph**: Open the graph by clicking the **Pipeline graph** tab in the bottom panel.
2. **Nodes**: Display the dependencies of the tables that are part of your pipeline as well as any metrics pertaining to them. Nodes that are part of the currently open files are highlighted in the pipeline graph. Hovering over a node displays a toolbar with options, including refresh the query. Right-clicking a node gives you the same options in a context menu. Clicking a node shows the [data preview](#data-previews) and table definition. When you edit a file, the tables defined in that file are highlighted in the graph.
3. **Open in tab**: To maximize the graph, select the icon on the top right of the bottom panel to open it in a separate tab.
4. **More options**: Additional options are at the bottom right, including zoom options and **More options** to display the graph in a vertical or horizontal layout.
