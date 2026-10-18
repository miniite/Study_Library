---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/multi_file_editor/01_What_is_the_Lakeflow_Pipelines_Edi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop and debug ETL pipelines with the Lakeflow Pipelines Editor - What is the Lakeflow Pipelines Editor? + Overview of the Lakeflow Pipelines Editor UI

[← overview](<_index.md>) · [Create a new ETL pipeline →](<02_Create_a_new_ETL_pipeline.md>) · section 1/13 of [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/13)** - Develop and debug pipelines in the Lakeflow Pipelines Editor, an IDE with a multi-file code editor, pipeline graph, data previews, and selective execution.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor](https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## What is the Lakeflow Pipelines Editor?

The Lakeflow Pipelines Editor is an IDE built for developing pipelines. It combines all pipeline development tasks on a single surface, supporting code-first workflows, folder-based code organization, selective execution, data previews, and pipeline graphs. Integrated with the Azure Databricks platform, it also enables version control, code reviews, and scheduled runs.

The following image shows the Lakeflow Pipelines Editor:

![Lakeflow Pipelines Editor](<../../_media/dlt_multi_file_editor_overview_9a660b_111dbf.png>)

The image shows the following features:

1. [**Pipeline asset browser**](#pipeline-assets-browser): Create, delete, rename, and organize pipeline assets. Also includes shortcuts to [pipeline configuration](#pipeline-settings).
2. [**Multi-file code editor with tabs**](#edit-pipeline-code): Work across multiple code files associated with a pipeline.
3. [**Pipeline-specific toolbar**](#pipeline-settings): Includes pipeline configuration options and has [pipeline-level run actions](#run-pipeline).
4. [**Interactive pipeline graph**](#dag): Get an overview of your tables, open the data previews bottom bar, and perform other table-related actions.
5. [**Table-level execution insights**](#execution-insights): Get execution insights for all tables or a single table in a pipeline. The insights refer to the latest pipeline run.
6. [**Issues panel**](#execution-insights): This feature summarizes errors, warnings, and insights across all files in the pipeline, and you can navigate to where the error occurred inside a specific file. It complements code-affixed error indicators.
7. [**Selective execution**](#run-pipeline): The code editor has features for step-by-step development, such as the ability to refresh only the tables in the current file using the **Run file** action, or to refresh a single table.
8. ![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) [**Genie Code**](<../de_agent/_index.md>): Create, update, and debug your pipelines using Genie Code, an agentic experience that automates multi-step workflows from data discovery and code generation to pipeline execution and resolving data quality issues.

Other important features:

- [**Data preview**](#data-previews): Inspect the data of your streaming tables and materialized views.
- [**Default pipeline folder structure**](#folder-structure): New pipelines include a predefined folder structure and sample code that you can use as a starting point for your pipeline.
