---
id: "TOOLS/Databricks/02_Data_Engineering_Pipelines/Delta_Live_Tables"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Delta Live Tables and Lakeflow Pipelines

**L4 Advanced** · [↑ Data Engineering Pipelines on Databricks](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Delta Live Tables (DLT, now Lakeflow Declarative Pipelines) lets you declare tables and their transformations, and the platform handles dependency order, incremental processing, quality expectations, retries and infrastructure.

### 1. The big picture
Hand-built pipelines need orchestration, checkpoints, error handling and quality checks. DLT is declarative: you define *what* each dataset is (a query), not *how* to run it. The framework builds the dependency graph, manages compute, applies incremental logic and records lineage and quality metrics. It suits medallion pipelines where reliability and maintainability matter more than custom control.

### 2. Core concepts and vocabulary
- **Pipeline** — the unit of deployment: a set of notebooks/files defining datasets, with settings (target, compute, mode).
- **Streaming table** — append-oriented table fed incrementally from a stream/Auto Loader source.
- **Materialized view** — result of a query kept up to date, incrementally refreshed when possible.
- **View** — temporary, pipeline-internal dataset, not published.
- **Expectation** — declarative data-quality rule with an action: `warn` (record), `drop` row, or `fail` update.
- **Triggered vs continuous** — run once on schedule vs always running for low latency.
- **`APPLY CHANGES` (AUTO CDC)** — declarative CDC processing, including SCD Type 1/2.
- **Development vs production mode** — dev reuses clusters and skips retries; production restarts and retries.
- **Event log** — table of pipeline events and quality metrics.

### 3. How it works, step by step
1. Write dataset definitions in SQL (`CREATE OR REFRESH STREAMING TABLE …`) or Python (`@dlt.table`, `dlt.read_stream`).
2. DLT parses references between datasets to form a DAG.
3. On update, it provisions compute, resolves the graph, and runs datasets in dependency order.
4. Streaming tables process only new data via checkpoints it manages; materialized views refresh incrementally if the query allows, else fully.
5. Expectations evaluate per row; metrics (passed/failed counts) are written to the event log.
6. Results are published to the target catalog/schema; lineage appears in Unity Catalog.
7. Failures retry automatically in production mode; you monitor in the pipeline UI.

### 4. Worked example
```sql
CREATE OR REFRESH STREAMING TABLE bronze_orders
AS SELECT *, current_timestamp() AS _ingested_at
FROM STREAM read_files('/Volumes/main/landing/orders/', format => 'json');

CREATE OR REFRESH STREAMING TABLE silver_orders (
  CONSTRAINT valid_id    EXPECT (order_id IS NOT NULL) ON VIOLATION DROP ROW,
  CONSTRAINT pos_amount  EXPECT (amount > 0)
)
AS SELECT order_id, CAST(amount AS DECIMAL(12,2)) amount, order_ts, customer_id
FROM STREAM(bronze_orders);

CREATE OR REFRESH MATERIALIZED VIEW gold_daily_sales
AS SELECT date(order_ts) day, sum(amount) revenue FROM silver_orders GROUP BY 1;
```
Python equivalent: `@dlt.table` plus `@dlt.expect_or_drop("valid_id", "order_id IS NOT NULL")`. Reading the result: the UI shows a graph bronze → silver → gold with counts; rows dropped by `valid_id` and rows violating `pos_amount` (recorded only) appear in quality metrics.

### 5. Under the hood
Pipelines are executed by a managed engine on automatically managed clusters (or serverless). Streaming tables keep checkpoints internally; a full refresh resets them and reprocesses everything. Materialized views use incremental refresh techniques where the plan is supported, otherwise recompute. `APPLY CHANGES INTO` handles out-of-order changes using a sequence column and implements SCD1/SCD2 without hand-written MERGE. The event log (a Delta table) holds flow progress, expectations and lineage records usable for monitoring queries.

### 6. Performance and design implications
- Let DLT own table maintenance (optimize, vacuum scheduling) where enabled.
- Use triggered mode for hourly/daily; continuous costs always-on compute.
- Keep expectations cheap; they run on every row.
- Avoid heavy Python UDFs; use SQL functions.
- Full refresh is costly — protect large tables with `pipelines.reset.allowed = false`.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `STREAMING TABLE` / `MATERIALIZED VIEW` | dataset types | ingestion vs aggregates |
| `EXPECT … ON VIOLATION DROP ROW / FAIL UPDATE` | quality rules | layer boundaries |
| `APPLY CHANGES INTO` / AUTO CDC | CDC + SCD | change feeds |
| Triggered / continuous mode | latency vs cost | schedule choice |
| Development / production mode | iteration vs reliability | environment |
| Event log queries | quality metrics | monitoring |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Declarative medallion pipelines with quality needs | Highly custom processing logic or non-Delta sinks |
| You want automatic orchestration and retries | You need fine control of cluster/library setup |
| CDC with SCD without hand-written MERGE | Source lacks reliable ordering column |

### 9. Common mistakes
- Full refresh by accident → huge reprocessing → disable reset on big tables.
- Using `fail` expectations everywhere → pipeline halts on minor issues → choose drop/warn by severity.
- Writing to the same table from outside DLT → managed-table conflict → DLT owns its tables.
- Running development mode in production → no retries → switch modes.
- Ignoring event-log metrics → silent quality decline.

### 10. 🎯 Interview kit
**30-second answer:** DLT is declarative: define streaming tables, materialized views and expectations; the engine builds the DAG, manages incremental processing, retries and compute, and records quality and lineage. `APPLY CHANGES` handles CDC/SCD.

**Structure a longer answer:** clarify need → dataset types → expectations → modes and cost → compare to hand-written jobs.

**Likely follow-ups:** *Streaming table vs MV?* *What does full refresh do?* *Expectation actions?*

**Signals interviewers look for:** knowing declarative trade-offs.

### 11. Check yourself
- [ ] Build a bronze→silver→gold pipeline with two expectations.
- [ ] Choose triggered vs continuous.
- [ ] Explain the three expectation actions.
- [ ] Describe what a full refresh resets.
<!-- explainer:end -->

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog and Compute › Definition: Lakeflow Declarative Pipelines
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Chapter 6. Building Production Pipelines › Introducing Delta Live Tables
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Capturing Data Changes › CDC in DLT
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Chapter 6. Building Production Pipelines › Materialized views
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Chapter 6. Building Production Pipelines › Live views
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Configuring DLT Pipelines › Examining DLT pipelines
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — D
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — DLT Expectations › Implementing DLT Pipelines
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Configuring DLT Pipelines › Modifying DLT pipelines
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Configuring DLT Pipelines › General configurations

