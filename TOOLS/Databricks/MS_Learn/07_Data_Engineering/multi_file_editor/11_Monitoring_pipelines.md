---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/multi_file_editor/11_Monitoring_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop and debug ETL pipelines with the Lakeflow Pipelines Editor - Monitoring pipelines

[← Pipeline configuration](<10_Pipeline_configuration.md>) · [Limitations and known issues →](<12_Limitations_and_known_issues.md>) · section 11/13 of [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/13)** - Develop and debug pipelines in the Lakeflow Pipelines Editor, an IDE with a multi-file code editor, pipeline graph, data previews, and selective execution.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor](https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks also provides features to monitor running pipelines. The editor shows the results and execution insights about the most recent run. It is optimized to help you to iterate efficiently while you develop your pipeline interactively.

The pipeline monitoring page allows you to view historical runs, which is useful when a pipeline is running on a schedule using a Job.

Note

There is a default monitoring experience, and an updated preview monitoring experience. The following section describes how to enable or disable the preview monitoring experience. For information about both experiences, see [Monitor pipelines in the UI](<../monitoring_ui/_index.md>).

The monitoring experience is available from the **Jobs & Pipelines** button on the left side of your workspace. You can also jump directly to the monitoring page from the editor by clicking the run results in the pipeline asset browser.

![Link to the monitoring page from the editor](<../../_media/link_to_monitoring_03d391_25b128.png>)

For more information about the monitoring page, see [Monitor pipelines in the UI](<../monitoring_ui/_index.md>). The monitoring UI includes the ability to return to the Lakeflow Pipelines Editor by selecting **Edit pipeline** from the header of the UI.

## Genie Code for pipeline development

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The Lakeflow Pipelines Editor integrates with Genie Code, which can generate, modify, and debug entire pipelines directly from natural language. For more information, see [Use Genie Code for pipeline development](<../de_agent/_index.md>).
