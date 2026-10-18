---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clone_2e9b9b"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Clone a table on Azure Databricks

**Learn page, split into 4 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone)

<!-- explainer:start -->
> **From Microsoft Learn** - Clone a Delta Lake or Apache Iceberg table on Azure Databricks to create an independent copy at a specific version. Deep clones copy both data and metadata. Shallow clones copy only metadata and reference source data files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Clone a Delta Lake or Apache Iceberg table using the `CLONE` command to create an independent copy at a specific version. Deep clones copy both data and metadata. Shallow clones copy only metadata and reference the source data files, using less compute and storage than deep clones.

Azure Databricks also supports cloning Parquet and Apache Iceberg tables. See [Incrementally clone Parquet and Apache Iceberg tables to Delta Lake](https://learn.microsoft.com/en-us/azure/databricks/ingestion/data-migration/clone-parquet) and [Clone a managed table that uses Iceberg](<../clone.md>).

For details on using clone with Unity Catalog, see [Shallow clone for Unity Catalog tables](<../clone_unity_catalog/_index.md>).

Note

Databricks recommends using OpenSharing to provide read-only access to tables across different organizations. See [What is OpenSharing?](<../../10_Data_sharing/opensharing/_index.md>).

## Sections (read in order)

1. [Clone types](<01_Clone_types.md>)
2. [Permissions](<02_Permissions.md>)
3. [Examples](<03_Examples.md>)
4. [Clone operation behavior for legacy Hive metastore](<04_Clone_operation_behavior_for_legac.md>)
