---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clustering/01_When_to_use_liquid_clustering"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/clustering"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use liquid clustering for tables - When to use liquid clustering

[← overview](<_index.md>) · [Enable liquid clustering →](<02_Enable_liquid_clustering.md>) · section 1/11 of [Use liquid clustering for tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - Liquid clustering replaces partitioning and Z-order for Delta Lake and managed Apache Iceberg tables, simplifying data layout and optimizing query performance. You can redefine clustering keys without rewriting existing data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/clustering](https://learn.microsoft.com/en-us/azure/databricks/tables/clustering); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends liquid clustering for all new tables, including streaming tables and materialized views. The following scenarios particularly benefit from clustering:

- Queries that filter on high cardinality columns.
- Tables with heavy data skew.
- Fast growing tables that require maintenance and tuning effort.
- Tables with concurrent write requirements.
- Tables with varied or changing access patterns.
- Tables where a typical partition key might return results from too many or too few partitions.

Tip

If your queries frequently group or filter on one column, such as finding the latest date for each category, prioritize that column using [Prioritize clustering keys with hierarchical clustering](#hierarchical-clustering). Prioritizing a high-cardinality column can reduce clustering effectiveness for your other clustering keys, so review the tradeoffs before applying it.
