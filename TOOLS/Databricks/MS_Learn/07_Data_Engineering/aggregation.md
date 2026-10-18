---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/aggregation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transform/aggregation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Aggregate data on Azure Databricks

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/transform/aggregation)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn the basics of data aggregation on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transform/aggregation](https://learn.microsoft.com/en-us/azure/databricks/transform/aggregation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article introduces the general semantics for aggregation and discusses the differences between results computed using batch queries, materialized views, and streaming.

## Batch aggregates

Batch aggregation is the default behavior observed when running an ad hoc query in SQL or processing data with Apache Spark DataFrames.

An aggregate query written against a table or data source computes the aggregate statistics for all records in the data source. Azure Databricks leverages optimizations and metadata whenever possible to optimize these queries, and can compute many aggregates effeciently for large datasets.

Batch aggregation latency and compute costs can increase as data size increases, and pre-computed frequently referenced aggregate values can save users substantial time and money. Databricks recommends using materialized views to incrementally update aggregate values. See [Incremental aggregates](#incremental).

## Stateful aggregates

Aggregates defined in streaming workloads are stateful. Stateful aggregates track observed records over time and recompute results when processing new data.

You must use watermarks when computing stateful aggregates. Omitting a watermark from a stateful aggregate query results in state information building up infinitely over time. This results in processing slowdowns and can lead to out-of-memory errors.

You should not use a stateful aggregate to calculate statistics over an entire dataset. Databricks recommends using materialized views for incremental aggregate calculation on an entire dataset. See [Incremental aggregates](#incremental).

Configuring workloads that compute stateful aggregates efficiently and correctly requires understanding how data arrives from source systems and how Azure Databricks uses watermarks, output modes, and trigger intervals to control query state and results computation.

## Incremental aggregates

You can use materialized views to compute many aggregate values incrementally. Materialized views automatically track changes in the data source and apply appropriate updates to aggregate values on refresh. The results returned by a materialzed view are equivalent to those returned by recomputing aggregate results on source data with a batch job or ad hoc query.

## Approximate aggregates

While Azure Databricks excels at computing on extremely large datasets, using approximation for aggregates can accelerate query processing and reduce costs when you don't require precise results.

Using `LIMIT` statements is sometimes good enough for getting a quick snapshot of data, but does not introduce randomness, or guarantee that sampling is distributed across the dataset.

Spark SQL has the following native methods for approximating aggregations on numeric or categorical data:

- [`approx_count_distinct` aggregate function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/approx_count_distinct)
- [`approx_percentile` aggregate function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/approx_percentile)
- [`approx_top_k` aggregate function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/approx_top_k)

You can also specify a sample percent with `TABLESAMPLE` to generate a random sample from a dataset and calculate approximate aggregates. See [TABLESAMPLE clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-sampling).

## Monitor datasets using aggregate statistcs

Data profiling uses aggregate statistics and data distributions to track data quality over time. You can generate reports to visualize trends and schedule alerts to flag unexpected changes in data. See [Data profiling](<../27_Unity_Catalog/data_profiling/_index.md>).
