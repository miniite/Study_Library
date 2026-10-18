---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/jdbc_connection/10_FAQ"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# JDBC connection - FAQ

[← Network connectivity](<09_Network_connectivity.md>) · [overview ↑](<_index.md>) · section 10/10 of [JDBC connection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Learn how to connect to external databases using JDBC with Unity Catalog connections, including driver installation, query options, and migration guidance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection](https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following frequently asked questions cover predicate pushdown behavior for JDBC connections.

### Does JDBC support predicate pushdown?

Yes. Filters are pushed down to the remote database by default for both the Spark Data Source API (`format('jdbc')`) and the [`remote_query` SQL function](<../remote_queries/_index.md>). Which predicates can be pushed depends on the JDBC driver and dialect, so run `EXPLAIN` on your query and inspect the physical plan to confirm which filters are pushed to the source. For the `remote_query` SQL function, you can control specific pushdowns (filters, limits, offsets, and aggregates) with options such as `pushdown.filters.enabled`; all are enabled by default.

Predicate pushdown is distinct from exposing table statistics to the query optimizer. JDBC and PySpark data sources don't expose statistics to the query optimizer to help select the order of operations, regardless of whether predicates are pushed down.
