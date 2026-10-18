---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clustering/11_Override_default_feature_enablemen"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/clustering"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use liquid clustering for tables - Override default feature enablement (optional)

[← Use liquid clustering from an external engine](<10_Use_liquid_clustering_from_an_exte.md>) · [overview ↑](<_index.md>) · section 11/11 of [Use liquid clustering for tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Liquid clustering replaces partitioning and Z-order for Delta Lake and managed Apache Iceberg tables, simplifying data layout and optimizing query performance. You can redefine clustering keys without rewriting existing data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/clustering](https://learn.microsoft.com/en-us/azure/databricks/tables/clustering); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can override default Delta Lake table feature enablement during liquid clustering enablement. This prevents upgrades of the reader and writer protocols associated with those table features. You must have an existing table to complete the following steps:

1. Use `ALTER TABLE` to set the table property that turns off one or more features. For example, to turn off deletion vectors run the following:

   ```sql
   ALTER TABLE table_name SET TBLPROPERTIES ('delta.enableDeletionVectors' = false);
   ```
2. Enable liquid clustering on the table by running the following:

   ```sql
   ALTER TABLE <table_name>
   CLUSTER BY (<clustering_columns>)
   ```

The following table has information on the Delta features you can override and how enablement affects compatibility with Databricks Runtime versions:

| Delta feature | Runtime compatibility | Property to override enablement | Effects on liquid clustering if turned off |
| --- | --- | --- | --- |
| Deletion vectors | Reads and writes require Databricks Runtime 12.2 LTS and above. | `'delta.enableDeletionVectors' = false` | Turning off deletion vectors also turns off row-level concurrency, making transactions and clustering operations more likely to conflict. See [Row-level concurrency](<../row_level_concurrency/_index.md>). `DELETE`, `MERGE`, and `UPDATE` commands might run slower. |
| Row tracking | Writes require Databricks Runtime 13.3 LTS and above. Can be read from any Databricks Runtime version. | `'delta.enableRowTracking' = false` | Turning off row tracking also turns off row-level concurrency, making transactions and clustering operations more likely to conflict. See [Row-level concurrency](<../row_level_concurrency/_index.md>). |
| Checkpoint V2 | Reads and writes require Databricks Runtime 13.3 LTS and above. | `'delta.checkpointPolicy' = 'classic'` | No effect on liquid clustering behavior. See [Checkpoint V2](<../checkpoint_v2.md>). |

## Limitations

- **Databricks Runtime 15.1 and below**: Clustering on write does not support source queries that include filters, joins, or aggregations.
- **Databricks Runtime 15.4 LTS and below**: You cannot create a table with liquid clustering enabled using a Structured Streaming write. You can use Structured Streaming to write data to an existing table with liquid clustering enabled.
- **Apache Iceberg v2**: Row-level concurrency isn't supported on managed Apache Iceberg v2 tables because deletion vectors and row tracking aren't supported.
  - Row-level concurrency is supported on managed Apache Iceberg v3 tables because the v3 spec supports deletion vectors and row tracking. See [Use Apache Iceberg v3 features](<../iceberg_v3.md>).
