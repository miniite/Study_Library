---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-pipeline"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure pipelines

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-pipeline)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure Lakeflow pipelines in the workspace UI: source code, target catalog and schema, compute, run-as identity, product edition, and pipeline mode.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-pipeline](https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-pipeline); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configure the basic settings for a pipeline, including source code, target catalog and schema, compute, and pipeline mode, in the workspace UI.

Databricks recommends developing new pipelines using serverless. For configuration instructions for serverless pipelines, see [Configure a serverless pipeline](<../serverless.md>).

The configuration instructions in this page use Unity Catalog. For instructions for configuring pipelines with legacy Hive metastore, see [Use Lakeflow pipelines with legacy Hive metastore](<../hive_metastore.md>).

This page discusses functionality for the current default publishing mode for pipelines. Pipelines created before February 5, 2025 might use the legacy publishing mode and `LIVE` virtual schema. See [LIVE schema (legacy)](<../live_schema.md>).

Note

The UI has an option to display and edit settings in JSON. You can configure most settings with either the UI or a JSON specification. Some advanced options are only available using the JSON configuration.

JSON configuration files are also helpful when deploying pipelines to new environments or using the CLI or [REST API](https://docs.databricks.com/api/workspace/pipelines).

For a complete reference to the pipeline JSON configuration settings, see [Pipeline configurations](<../properties/_index.md>).

## Sections (read in order)

1. [Pipeline settings + Configure a new pipeline](<01_Pipeline_settings_Configure_a_new.md>)
2. [Compute configuration options](<02_Compute_configuration_options.md>)
3. [Set the run-as user](<03_Set_the_run_as_user.md>)
4. [Other configuration considerations](<04_Other_configuration_considerations.md>)
