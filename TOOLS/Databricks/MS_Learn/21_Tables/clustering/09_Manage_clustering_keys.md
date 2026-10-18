---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clustering/09_Manage_clustering_keys"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/clustering"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use liquid clustering for tables - Manage clustering keys

[← Force reclustering](<08_Force_reclustering.md>) · [Use liquid clustering from an external engine →](<10_Use_liquid_clustering_from_an_exte.md>) · section 9/11 of [Use liquid clustering for tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Liquid clustering replaces partitioning and Z-order for Delta Lake and managed Apache Iceberg tables, simplifying data layout and optimizing query performance. You can redefine clustering keys without rewriting existing data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/clustering](https://learn.microsoft.com/en-us/azure/databricks/tables/clustering); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### See how a table is clustered

You can use `DESCRIBE` commands to see the clustering keys for a table, as in the following examples:

```sql
DESCRIBE TABLE table_name;

DESCRIBE DETAIL table_name;
```

### Change clustering keys

You can change clustering keys for a table at any time by running an `ALTER TABLE` command, as in the following example:

```sql
ALTER TABLE table_name CLUSTER BY (new_column1, new_column2);
```

When you change clustering keys, subsequent `OPTIMIZE` and write operations use the new clustering approach, but existing data is not rewritten. To rewrite existing data with the updated clustering keys, see [Force reclustering](#optimize-full).

You can also turn off clustering by setting the keys to `NONE`, as in the following example:

```sql
ALTER TABLE table_name CLUSTER BY NONE;
```

Setting cluster keys to `NONE` does not rewrite clustered data, but prevents future `OPTIMIZE` operations from using clustering keys.
