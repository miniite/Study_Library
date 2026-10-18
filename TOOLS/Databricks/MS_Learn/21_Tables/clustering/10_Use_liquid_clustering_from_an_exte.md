---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clustering/10_Use_liquid_clustering_from_an_exte"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/clustering"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use liquid clustering for tables - Use liquid clustering from an external engine

[← Manage clustering keys](<09_Manage_clustering_keys.md>) · [Override default feature enablement (optional) →](<11_Override_default_feature_enablemen.md>) · section 10/11 of [Use liquid clustering for tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Liquid clustering replaces partitioning and Z-order for Delta Lake and managed Apache Iceberg tables, simplifying data layout and optimizing query performance. You can redefine clustering keys without rewriting existing data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/clustering](https://learn.microsoft.com/en-us/azure/databricks/tables/clustering); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can enable liquid clustering on managed Iceberg tables from external Iceberg engines. To enable liquid clustering, specify partition columns when creating a table. Unity Catalog interprets the partitions as clustering keys. For example, run the command below in OSS Spark:

```sql
CREATE OR REPLACE TABLE main.schema.icebergTable
PARTITIONED BY c1;
```

To turn off liquid clustering:

```sql
ALTER TABLE main.schema.icebergTable DROP PARTITION FIELD c2;
```

To change clustering keys using Iceberg partition evolution:

```sql
ALTER TABLE main.schema.icebergTable ADD PARTITION FIELD c2;
```

If you specify a partition using a bucket transform, Unity Catalog drops the expression and uses the column as a clustering key:

```sql
CREATE OR REPLACE TABLE main.schema.icebergTable
PARTITIONED BY (bucket(c1, 10));
```

## Compatibility for tables with liquid clustering

Liquid clustering uses Delta Lake table features that require specific Databricks Runtime versions for reading and writing. Tables created with liquid clustering in Databricks Runtime 14.3 LTS and above use checkpoint V2 by default. You can read and write tables with checkpoint V2 in Databricks Runtime 13.3 LTS and above. See [Checkpoint V2](<../checkpoint_v2.md>).

To support readers using Databricks Runtime 12.2 LTS to 13.2, disable checkpoint V2 and downgrade the table protocol. See [Downgrade to classic](<../checkpoint_v2.md#downgrade>).
