---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/performance_recommendations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakehouse Federation performance recommendations

**Learn page, split into 5 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to improve the performance of Databricks Lakehouse Federation queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations](https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides guidance for improving the performance of Lakehouse Federation queries.

## Sections (read in order)

1. [Combine multiple predicates using the `AND` operator](<01_Combine_multiple_predicates_using.md>)
2. [Set the size of batches fetched from the remote database](<02_Set_the_size_of_batches_fetched_fr.md>)
3. [Set the partition size parameter (Snowflake)](<03_Set_the_partition_size_parameter_S.md>)
4. [Enable parallel reads for JDBC connectors](<04_Enable_parallel_reads_for_JDBC_con.md>)
5. [Join pushdown in Lakehouse Federation](<05_Join_pushdown_in_Lakehouse_Federat.md>)
