---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/incremental_refresh/08_Refresh_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incremental refresh for materialized views - Refresh policy

[← Determine the refresh type of an update](<07_Determine_the_refresh_type_of_an_u.md>) · [overview ↑](<_index.md>) · section 8/8 of [Incremental refresh for materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Incremental refresh for materialized views detects changes in source data and recomputes only what changed, saving compute on serverless pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh](https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, Azure Databricks automatically selects the most cost-effective refresh strategy (incremental or full) based on query structure, data change volume, and system cost modeling. This default behavior optimizes refresh performance without requiring manual configuration.

Some workloads, however, require more predictable or explicitly controlled refresh behavior. To support these scenarios, you can specify a `REFRESH POLICY` in the materialized view definition. A refresh policy controls whether Azure Databricks performs incremental refresh, when it may fall back to a full refresh, and whether a refresh should fail instead of performing a full recompute.

Using `REFRESH POLICY`, you can configure the system to:

- `AUTO` (default) - Use automatic, cost-based selection. Databricks chooses incremental or full refresh based on efficiency and query capabilities. Recommended for most users.
- `INCREMENTAL` - Prefer incremental refresh. Databricks performs incremental refresh whenever possible. It falls back to a full refresh if the query plan no longer supports incremental refresh.
- `INCREMENTAL STRICT` - Strictly require incremental refresh. Incremental refresh is required during normal operation. If incrementalization is not possible, the refresh or create operation fails.
- `FULL` - Always perform full refreshes. Databricks never performs incremental refresh, even when the query is incrementalizable.

### SQL

```sql
-- Create a materialized view with an incremental refresh policy
CREATE MATERIALIZED VIEW IF NOT EXISTS my_mv
REFRESH POLICY INCREMENTAL
AS SELECT a, sum(b) AS sum_b FROM my_catalog.example.my_table GROUP BY a;
```

### Python

```python
from pyspark import pipelines as dp

@dp.materialized_view(
  refresh_policy = 'incremental_strict'
)
def my_mv():
  return spark.read.table("main.default.source_table")
```

The optimal refresh policy depends on your workload characteristics:

- `AUTO` is appropriate for most workloads. It balances cost and performance and adapts automatically when query behavior changes.
- `INCREMENTAL` is useful when incremental refresh provides benefits, but it is acceptable for Azure Databricks to perform full refreshes when incrementalization becomes temporarily unavailable (such as when row-tracking on a source table is turned off).
- `INCREMENTAL STRICT` should be used when incremental refresh is required to meet cost, performance, or SLA constraints, and unexpected full refreshes are unacceptable. This policy is recommended when users prefer the update to fail, allowing them to debug the issue rather than proceed with a full refresh.
- `FULL` is suitable when incremental refresh provides little benefit, the dataset is small, or the query structure frequently changes in ways that prevent incrementalization.

For more details, and syntax, see [REFRESH POLICY clause (pipelines)](<../ldp_sql_ref_create_materialized_view_refresh.md>), or if the dataset is defined in Databricks SQL, [REFRESH POLICY clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-materialized-view-refresh-policy).
