---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/multi_file_editor/02_Create_a_new_ETL_pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop and debug ETL pipelines with the Lakeflow Pipelines Editor - Create a new ETL pipeline

[← What is the Lakeflow Pipelines Editor? + Overview of the Lakeflow Pipelines Editor UI](<01_What_is_the_Lakeflow_Pipelines_Edi.md>) · [Open an existing ETL pipeline →](<03_Open_an_existing_ETL_pipeline.md>) · section 2/13 of [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/13)** - Develop and debug pipelines in the Lakeflow Pipelines Editor, an IDE with a multi-file code editor, pipeline graph, data previews, and selective execution.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor](https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a new ETL pipeline using the Lakeflow Pipelines Editor, follow these steps:

1. At the top of the sidebar, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **New** and then select ![Pipeline icon.](<../../_media/pipelineicon_2221aa_c2cb8b.svg>) **ETL pipeline**.

   A pipeline is automatically created with the following default settings:

   - [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>)
   - [Current channel](https://learn.microsoft.com/en-us/azure/databricks/release-notes/dlt/#runtime-channels)
   - [Serverless compute](<../../18_Compute/serverless.md>)

   You can adjust these settings from the pipeline toolbar.
2. At the top, give your pipeline a unique name.
3. Next to the name, the default catalog and schema chosen for you are displayed.

   The default [catalog](<../../06_Data_guides/catalogs.md>) and the default [schema](<../../06_Data_guides/schemas.md>) are where datasets are read from or written to when you do not qualify datasets with a catalog or schema in your code. See [Database objects in Azure Databricks](<../../06_Data_guides/database_objects.md>) for more information.

   Click the catalog and schema to change the defaults for your pipeline.
4. Your pipeline has a blank `my_transformation` file by default. Switch this file between Python and SQL by choosing from the language drop-down list. Write code in this file directly, or choose one of the following options to get started quickly:

   - ![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) **Create with Genie Code**: Describe your pipeline using natural language and let Genie Code build it for you.
   - **Use sample code**: Create a default folder structure and sample code in the language of the current file.

   ![New my_transformation source file with options.](<../../_media/new_pipeline_source_file_a3e663_744ac6.png>)

   For more advanced options, expand the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) menu (to the right of the ![Code icon.](<../../_media/codeicon_10f426_d14f24.svg>) **Use sample code** button) to:

   - **Add existing source code**: Associate your pipeline with code files already available in your workspace, including Git folders.
   - **Set up as source controlled**: Use a Declarative Automation Bundles project for source control and CI/CD support. See [Create a source-controlled pipeline](<../source_controlled/_index.md>).
   - **Use Hive metastore**: Create a pipeline with legacy settings.

Alternatively, you can create an ETL pipeline from the workspace browser:

1. Click **Workspace** in the left side panel.
2. Select any folder, including Git folders.
3. Click **Create** in the upper-right corner, and click **ETL pipeline**.

You can also create an ETL pipeline from the jobs and pipelines page:

1. In your workspace, click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** in the sidebar.
2. Under **New**, click **ETL Pipeline**.

Tip

The Databricks CLI provides commands to create, modify, and manage your pipelines from a terminal. See [`pipelines` command group](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/pipelines-commands).
