---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/optimize_joins"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transform/optimize-joins"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize join performance in Azure Databricks

**Learn page** · `best-practice` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/transform/optimize-joins)

<!-- explainer:start -->
> **From Microsoft Learn** - Optimize join performance in Azure Databricks: avoid cross joins, order joins smallest-first, save intermediate results, and keep fresh table statistics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transform/optimize-joins](https://learn.microsoft.com/en-us/azure/databricks/transform/optimize-joins); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With Azure Databricks you can create joins across your batch or streaming tables. Some joins can be expensive. The following can help you optimize your joins.

For more information about joins, see [Work with joins on Azure Databricks](<join.md>).

Compute with Photon enabled always selects the best join type. See [What is Photon?](<../18_Compute/photon.md>). Using a recent Databricks Runtime version with Photon enabled generally provides good join performance, but you should also consider the following recommendations:

- Cross joins are expensive. Remove cross joins from workloads and queries that require low latency or frequent recomputation.
- Join order matters. When performing multiple joins, always join your smallest tables first and then join the result with larger tables.
- The optimizer can struggle on queries with many joins and aggregations. Saving out intermediate results can accelerate query planning and computing results.
- Keep fresh statistics to improve performance. Predictive optimization automatically updates and maintains statistics. See [Predictive optimization for Unity Catalog managed tables](<../21_Tables/predictive_optimization/_index.md>).

  You can also run the query `ANALYZE TABLE table_name COMPUTE STATISTICS` to update statistics in the query planner.

Note

In Databricks Runtime 14.3 LTS and above, you can modify the columns that Delta Lake collects stats on for data skipping and then recompute existing statistics in the Delta log. See [Specify statistics columns](<../21_Tables/data_skipping.md#stats-cols>).
