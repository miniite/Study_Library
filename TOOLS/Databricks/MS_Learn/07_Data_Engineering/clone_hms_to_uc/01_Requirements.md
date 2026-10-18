---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/clone_hms_to_uc/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Unity Catalog pipeline by cloning a Hive metastore pipeline - Requirements

[← overview](<_index.md>) · [Clone a pipeline with the Databricks REST API →](<02_Clone_a_pipeline_with_the_Databric.md>) · section 1/4 of [Create a Unity Catalog pipeline by cloning a Hive metastore pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Migrate a Hive metastore pipeline to Unity Catalog with the clone a pipeline REST API, which copies source code, configuration, and streaming table checkpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc](https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following are required before cloning a pipeline:

- To clone a Hive metastore pipeline, the tables and views defined in the pipeline must publish tables to a target schema. To learn how to add a target schema to a pipeline, see [Configure a pipeline to publish to Hive metastore](<../hive_metastore.md#publish>).
- References to Hive metastore managed tables or views in the pipeline to clone must be fully qualified with the catalog (`hive_metastore`), schema, and table name. For example, in the following code creating a `customers` dataset, the table name argument must be updated to `hive_metastore.sales.customers`:

  ```python
  @dp.table
  def customers():
    return spark.read.table("sales.customers").where(...)
  ```
- Do not edit the source code for the source Hive metastore pipeline while a clone operation is in progress, including notebooks configured as part of the pipeline and any modules stored in Git folders or workspace files.
- The source Hive metastore pipeline must not be running when you start the clone operation. If an update is running, stop it or wait for it to complete.

The following are other important considerations before cloning a pipeline:

- If tables in the Hive metastore pipeline specify a storage location using the `path` argument in Python or `LOCATION` in SQL, pass the `"pipelines.migration.ignoreExplicitPath": "true"` configuration to the clone request. Setting this configuration is included in the instructions below.
- If the Hive metastore pipeline includes an Auto Loader source that specifies a value for the `cloudFiles.schemaLocation` option, and the Hive metastore pipeline remains operational after creating the Unity Catalog clone, you must set the `mergeSchema` option to `true` in both the Hive metastore pipeline and the cloned Unity Catalog pipeline. Adding this option to the Hive metastore pipeline before cloning copies the option to the new pipeline.
