---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/incremental_refresh/01_Refreshes_run_on_serverless_comput"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incremental refresh for materialized views - Refreshes run on serverless compute + What are the refresh semantics for materialized views?

[← overview](<_index.md>) · [Data source considerations for materialized views →](<02_Data_source_considerations_for_mat.md>) · section 1/8 of [Incremental refresh for materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Incremental refresh for materialized views detects changes in source data and recomputes only what changed, saving compute on serverless pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh](https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Refreshes run on serverless compute

Refresh operations are run on serverless pipelines, regardless if the operation was defined as standalone or with Lakeflow pipelines.

For standalone materialized views, your workspace does not need to be enabled for serverless Lakeflow pipelines. The refresh uses a serverless pipeline automatically.

For materialized views defined using Lakeflow pipelines, you must configure the pipeline to use serverless. See [Configure a serverless pipeline](<../serverless.md>).

Materialized views guarantee equivalent results to batch queries. For example, consider the following aggregate query:

```sql
SELECT account_id,
  COUNT(txn_id) txn_count,
  SUM(txn_amount) account_revenue
FROM transactions_table
GROUP BY account_id
```

When you run this query using any Azure Databricks product, the result is computed using batch semantics to aggregate all records in the source `transactions_table`, meaning that all source data is scanned and aggregated in one operation.

Note

Some Azure Databricks products cache results automatically within or across sessions if data sources have not changed after the last query has run. Automatic caching behaviors differ from materialized views.

The following example turns this batch query into a materialized view:

### SQL

```sql
CREATE OR REPLACE MATERIALIZED VIEW transaction_summary AS
SELECT account_id,
  COUNT(txn_id) txn_count,
  SUM(txn_amount) account_revenue
FROM transactions_table
GROUP BY account_id
```

### Python

```python
@dp.materialized_view()
def transaction_summary():
  return (spark.read.table("transactions_table")
    .groupBy("account_id")
    .agg(
      count("*").alias("txn_count"),
      sum("txn_amount").alias("account_revenue")
    )
  )
```

When you refresh a materialized view, the computed result is identical to the batch query semantics. This query is an example of a materialized view that can be incrementally refreshed, meaning that the refresh operation makes a best-effort attempt to only process new or changed data in the source `transactions_table` to compute the results.
