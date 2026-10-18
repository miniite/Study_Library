---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_pipeline/01_Pipeline_settings_Configure_a_new"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-pipeline"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure pipelines - Pipeline settings + Configure a new pipeline

[← overview](<_index.md>) · [Compute configuration options →](<02_Compute_configuration_options.md>) · section 1/4 of [Configure pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Configure Lakeflow pipelines in the workspace UI: source code, target catalog and schema, compute, run-as identity, product edition, and pipeline mode.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-pipeline](https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-pipeline); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Pipeline settings

Pipeline settings fall into two categories:

- **Source code**: The collection of files that declare datasets using pipeline syntax. See [Configure source code](#source-code).
- **Infrastructure**: Settings that control compute, how updates are processed, and where tables are stored.

Most settings have reasonable defaults, but two require attention before running in production:

- **Target catalog and schema**: To make data available outside the pipeline, declare a target catalog and schema. Data is published to Unity Catalog by default. See [Set the target catalog and schema](<../target_schema.md>).
- **Data access**: The compute used for execution must have permissions configured for your data sources and, if specified, a storage location.

To configure a new pipeline, do the following:

1. At the top of the sidebar, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **New** and then select ![Pipeline icon.](<../../_media/pipelineicon_2221aa_c2cb8b.svg>) **ETL pipeline**.
2. At the top, give your pipeline a unique name.
3. Under the name, you can see the default catalog and schema that have been chosen for you. Change these to give your pipeline different defaults.

   The default [catalog](<../../06_Data_guides/catalogs.md>) and the default [schema](<../../06_Data_guides/schemas.md>) are where datasets are read from or written to when you do not qualify datasets with a catalog or schema in your code. See [Database objects in Azure Databricks](<../../06_Data_guides/database_objects.md>) for more information.
4. Select your preferred option to create a pipeline:

   - **Start with sample code in SQL** to create a new pipeline and folder structure, including sample code in SQL.
   - **Start with sample code in Python** to create a new pipeline and folder structure, including sample code in Python.
   - **Start with a single transformation** to create a new pipeline and folder structure, with a new blank code file.
   - **Add existing assets** to create a pipeline that you can associate with existing code files in your workspace.
   - **Create a source-controlled project** to create a pipeline with a new Declarative Automation Bundles project, or to add the pipeline to an existing bundle.

   You can have both SQL and Python source code files in your ETL pipeline. When creating a new pipeline and choosing a language for the sample code, the language is only for the sample code included in your pipeline by default.
5. When you make your selection, you are redirected to the newly created pipeline.

   The ETL pipeline is created with the following default settings:

   - [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>)
   - [Current channel](https://learn.microsoft.com/en-us/azure/databricks/release-notes/dlt/#runtime-channels)
   - [Serverless compute](<../../18_Compute/serverless.md>)

   This configuration is recommended for many use cases, including development and testing, and is well-suited to production workloads that should run on a schedule. For details on scheduling pipelines, see [Pipeline task for jobs](<../pipeline/_index.md>).

   You can adjust these settings from the pipeline toolbar.

Alternatively, you can create an ETL pipeline from the workspace browser:

1. Click **Workspace** in the left side pane.
2. Select any folder, including Git folders.
3. Click **Create** in the upper-right corner, and click **ETL pipeline**.

You can also create an ETL pipeline from the jobs and pipelines page:

1. In your workspace, click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** in the sidebar.
2. Under **New**, click **ETL Pipeline**.
