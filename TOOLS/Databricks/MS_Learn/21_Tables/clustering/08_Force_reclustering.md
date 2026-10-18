---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clustering/08_Force_reclustering"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/clustering"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use liquid clustering for tables - Force reclustering

[← How to trigger clustering](<07_How_to_trigger_clustering.md>) · [Manage clustering keys →](<09_Manage_clustering_keys.md>) · section 8/11 of [Use liquid clustering for tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - Liquid clustering replaces partitioning and Z-order for Delta Lake and managed Apache Iceberg tables, simplifying data layout and optimizing query performance. You can redefine clustering keys without rewriting existing data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/clustering](https://learn.microsoft.com/en-us/azure/databricks/tables/clustering); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Databricks Runtime 16.4 LTS and above, you can force reclustering of all records in a table with the following syntax:

```sql
OPTIMIZE table_name FULL;
```

Important

Running `OPTIMIZE <table_name> FULL` reclusters all existing data as necessary. For large tables that have not previously been clustered on the specified keys, this operation might take hours.

Run **`OPTIMIZE <table_name> FULL`** when you enable clustering for the first time or change clustering keys. If you have previously run `OPTIMIZE <table_name> FULL` and there has been no change to clustering keys, `OPTIMIZE <table_name> FULL` runs the same as `OPTIMIZE`. In this scenario, `OPTIMIZE` uses an incremental approach and only rewrites files that haven't previously been compacted. Always use `OPTIMIZE <table_name> FULL` to ensure that data layout reflects the current clustering keys.

### Partial recluster

In Databricks Runtime 18.1 and above, you can force reclustering for a subset of records using `OPTIMIZE <table_name> FULL WHERE <predicate>`. A file is included if any part of its range overlaps with the predicate. See [Parameters](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-optimize#params).

```sql
OPTIMIZE events FULL WHERE event_date >= '2025-01-01';
```

## Read data from a clustered table

You can read data in a clustered Delta Lake table using any Delta Lake client that supports reading deletion vectors. Using the Iceberg REST Catalog API, you can read data in a clustered Iceberg table. Liquid clustering improves query performance through automatic data skipping when filtering on clustering keys.

```sql
SELECT * FROM table_name WHERE cluster_key_column_name = "some_value";
```
