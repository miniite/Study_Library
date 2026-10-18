---
id: "TOOLS/Databricks/MS_Learn/18_Compute/dedicated_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/dedicated-limitations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dedicated compute requirements and limitations

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/dedicated-limitations)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about limitations and requirements for dedicated compute access mode.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/dedicated-limitations](https://learn.microsoft.com/en-us/azure/databricks/compute/dedicated-limitations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page outlines requirements and limitations for dedicated compute. Most dedicated compute limitations are runtime-dependent, as feature support has been added over time.

Important

Init scripts and libraries have different support across access modes and Databricks Runtime versions. See [Where can init scripts be installed?](<init_scripts.md#compatibility>) and [Compute-scoped libraries](<libraries/_index.md>).

Dedicated compute assigned to a group has additional limitations. See [Group access limitations](<group_access.md#group-cluster-limitation>).

## Fine-grained access control support

Fine-grained access control is supported on dedicated compute with certain requirements:

- Your workspace must be enabled for serverless compute.
- Read operations are supported on Databricks Runtime 15.4 LTS and above.
- Write operations are supported on Databricks Runtime 16.3 and above. See [Support for DDL, SHOW, DESCRIBE, and other commands](<single_user_fgac/_index.md>).

- If your workspace was deployed with a firewall or has outbound network restrictions, you must open ports 8443-8451 to enable fine-grained access control on dedicated compute. See [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<../26_Security_compliance/vnet_inject/_index.md>).

If your dedicated compute is running on Databricks Runtime 15.3 or below:

- You cannot access a table that has a [row filter or column mask](<../27_Unity_Catalog/filters_and_masks/_index.md>).
- You cannot access [dynamic views](<../06_Data_guides/dynamic.md>).
- To read from any view, you must have `SELECT` on all tables and views that are referenced by the view.

## Streaming and materialized view requirements on dedicated compute

- To query a table that another user created using Lakeflow pipelines, including streaming table and materialized view, your workspace must be enabled for serverless compute and your dedicated compute must be on Databricks Runtime 15.4 or above. See [Use standalone streaming tables](<../09_Data_warehousing/streaming/_index.md>) and [Use standalone materialized views](<../09_Data_warehousing/materialized/_index.md>).
- Asynchronous checkpointing is supported on Databricks Runtime 12.2 LTS and above.
- Using `StreamingQueryListener` to interact with objects managed by Unity Catalog is supported on Databricks Runtime 15.1 and above.
- Python `foreachBatch` does not support `ThreadPoolExecutor` or multi-threaded execution. Multi-threaded execution may not throw errors but can result in data corruption or inconsistent results.

## Spark API limitations

- To read data in Unity Catalog volumes or external locations, use the DataFrame API, such as `spark.read`. RDD-based file APIs don't support these paths, including `sc.textFile`, `sc.wholeTextFiles`, `sc.binaryFiles`, `sc.binaryRecords`, `sc.sequenceFile`, `sc.hadoopFile`, and `sc.newAPIHadoopFile`. See [Limitations](<../06_Data_guides/volumes/05_Limitations.md#limitations>).
- `sc.setCheckpointDir` supports Unity Catalog volume paths but not external locations. See [DataFrame checkpoints in volumes](<../06_Data_guides/volume_files/_index.md>).

## User-defined functions

- Unity Catalog Python UDFs are not supported on dedicated compute. Use serverless compute, standard access mode compute, a serverless or pro SQL warehouse, or Lakeflow pipelines to run Unity Catalog Python UDFs. See [SQL and Python user-defined functions (UDFs) in Unity Catalog](<../23_Developers/unity_catalog/_index.md>).
