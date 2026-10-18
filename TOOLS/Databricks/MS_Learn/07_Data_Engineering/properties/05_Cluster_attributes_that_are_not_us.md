---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/properties/05_Cluster_attributes_that_are_not_us"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/properties"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline properties reference - Cluster attributes that are not user-settable

[← Pipelines trigger interval](<04_Pipelines_trigger_interval.md>) · [overview ↑](<_index.md>) · section 5/5 of [Pipeline properties reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Reference for Lakeflow pipelines configuration settings, table properties, trigger intervals, and cluster attributes that are not user-settable.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/properties](https://learn.microsoft.com/en-us/azure/databricks/ldp/properties); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Because pipelines manage cluster lifecycles, many cluster settings are set by the system and cannot be manually configured by users, either in a pipeline configuration or in a cluster policy used by a pipeline. The following table lists these settings and why they cannot be manually set.

*Lakeflow pipelines only. SDP does not manage compute, so these cluster attributes do not apply*

- **`cluster_name`**

  SDP sets the names of the clusters used to run pipeline updates. These names cannot be overridden.
- **`data_security_mode`**

  **`access_mode`**

  These values are automatically set by the system.
- **`spark_version`**

  SDP clusters run on a custom version of Databricks Runtime that is continually updated to include the latest features. The version of Spark is bundled with the Databricks Runtime version and cannot be overridden.
- **`autotermination_minutes`**

  Because SDP manages cluster auto-termination and reuse logic, the cluster auto-termination time cannot be overridden.
- **`runtime_engine`**

  Although you can control this field by enabling Photon for your pipeline, you cannot set this value directly.
- **`effective_spark_version`**

  This value is automatically set by the system.
- **`cluster_source`**

  This field is set by the system and is read-only.
- **`docker_image`**

  Because SDP manages the cluster lifecycle, you cannot use a custom container with pipeline clusters.
- **`workload_type`**

  This value is set by the system and cannot be overridden.

## Source and query options

Some data ingestion and processing behaviors are configured on the data source or query rather than as pipeline properties. These include schema evolution, schema hints and inference, ingestion rate limits, and file filtering. To configure them, use the options for [read\_files](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_files) and [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/). For schema evolution with `from_json`, see [Infer and evolve the schema using `from_json` in pipelines](<../from_json_schema_evolution/_index.md>).
