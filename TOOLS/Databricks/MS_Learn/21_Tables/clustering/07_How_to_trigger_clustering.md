---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clustering/07_How_to_trigger_clustering"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/clustering"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use liquid clustering for tables - How to trigger clustering

[← Write data to a clustered table](<06_Write_data_to_a_clustered_table.md>) · [Force reclustering →](<08_Force_reclustering.md>) · section 7/11 of [Use liquid clustering for tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - Liquid clustering replaces partitioning and Z-order for Delta Lake and managed Apache Iceberg tables, simplifying data layout and optimizing query performance. You can redefine clustering keys without rewriting existing data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/clustering](https://learn.microsoft.com/en-us/azure/databricks/tables/clustering); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Predictive optimization automatically runs OPTIMIZE commands for enabled tables. See [Predictive optimization for Unity Catalog managed tables](<../predictive_optimization/_index.md>). When using Predictive optimization, Databricks recommends disabling any scheduled OPTIMIZE jobs.

To trigger clustering, you must use Databricks Runtime 13.3 LTS or above. Databricks recommends Databricks Runtime 17.3 LTS and above for faster OPTIMIZE performance on large tables. Use the `OPTIMIZE` command on your table:

```sql
OPTIMIZE table_name;
```

Liquid clustering is **incremental**, meaning that `OPTIMIZE` only rewrites data as necessary to accommodate data that needs clustering. `OPTIMIZE` does not rewrite data files with clustering keys that don't match the data being clustered. See [Force reclustering](#optimize-full).

If you aren't using predictive optimization, Databricks recommends scheduling regular `OPTIMIZE` jobs to cluster data. For tables experiencing many updates or inserts, Databricks recommends scheduling an `OPTIMIZE` job every one or two hours. Because liquid clustering is incremental, most `OPTIMIZE` jobs for clustered tables run quickly.
