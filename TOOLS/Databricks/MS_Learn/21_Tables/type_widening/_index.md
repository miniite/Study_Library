---
id: "TOOLS/Databricks/MS_Learn/21_Tables/type_widening"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Type widening

**Learn page, split into 8 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening)

<!-- explainer:start -->
> **From Microsoft Learn** - Delta Lake type widening on Azure Databricks allows you to change column data types to a wider type without rewriting data files, supporting manual and schema-evolution-driven type changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening](https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Available on Delta Lake tables in Databricks Runtime 15.4 LTS and above, type widening allows you to change column data types to a wider type without rewriting data files.

All Unity Catalog managed tables use Delta Lake by default. See [Unity Catalog managed tables for Delta Lake and Apache Iceberg](<../managed/_index.md>).

Note

Enabling type widening upgrades the reader and writer protocols. This might affect compatibility with external Delta Lake clients. See [Delta Lake feature compatibility and protocols](<../feature_compatibility/_index.md>).

Tables with type widening enabled can only be read by Databricks Runtime 15.4 LTS and above.

## Sections (read in order)

1. [Supported type changes](<01_Supported_type_changes.md>)
2. [Widen types with automatic schema evolution](<02_Widen_types_with_automatic_schema.md>)
3. [Auto Loader](<03_Auto_Loader.md>)
4. [Disable the type widening table feature](<04_Disable_the_type_widening_table_fe.md>)
5. [Streaming from a Delta Lake table](<05_Streaming_from_a_Delta_Lake_table.md>)
6. [Lakeflow pipelines](<06_Lakeflow_pipelines.md>)
7. [OpenSharing](<07_OpenSharing.md>)
8. [Limitations](<08_Limitations.md>)
