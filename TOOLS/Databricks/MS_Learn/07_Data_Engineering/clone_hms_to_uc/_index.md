---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/clone_hms_to_uc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Unity Catalog pipeline by cloning a Hive metastore pipeline

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc)

<!-- explainer:start -->
> **From Microsoft Learn** - Migrate a Hive metastore pipeline to Unity Catalog with the clone a pipeline REST API, which copies source code, configuration, and streaming table checkpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc](https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `clone a pipeline` request in the Databricks REST API copies an existing pipeline that publishes to the Hive metastore into a new pipeline that publishes to Unity Catalog. When you call the `clone a pipeline` request, it:

- Copies the source code and configuration from the existing pipeline to a new one, applying any configuration overrides you've specified.
- Updates materialized view and streaming table definitions and references with the required changes for those objects to be managed by Unity Catalog.
- Starts a pipeline update to migrate the existing data and metadata, such as checkpoints, for any streaming tables in the pipeline. This allows those streaming tables to resume processing at the same point as the original pipeline.

After the clone operation is complete, both the original and new pipelines can run independently.

The following examples call the API request directly and through a Python script from a Databricks notebook.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Clone a pipeline with the Databricks REST API](<02_Clone_a_pipeline_with_the_Databric.md>)
3. [Clone a pipeline from a Databricks notebook](<03_Clone_a_pipeline_from_a_Databricks.md>)
4. [Limitations](<04_Limitations.md>)
