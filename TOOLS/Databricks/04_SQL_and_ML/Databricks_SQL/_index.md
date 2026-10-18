---
id: "TOOLS/Databricks/04_SQL_and_ML/Databricks_SQL"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Databricks SQL, Warehouses and Dashboards

**L4 Advanced** · [↑ Databricks SQL and Machine Learning](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Databricks SQL gives analysts a warehouse-style experience on the lakehouse — SQL warehouses, a query editor, dashboards, alerts and BI connectivity — running on Photon directly over Delta tables.

### 1. The big picture
Not everyone writes Spark. Databricks SQL serves analysts and BI tools with SQL-first compute that scales for concurrency, caches results and connects via JDBC/ODBC to Power BI, Tableau and others. Data stays in Delta tables governed by Unity Catalog; there is no separate warehouse copy.

### 2. Core concepts and vocabulary
- **SQL warehouse** — compute endpoint for SQL: Classic, Pro, Serverless.
- **T-shirt size** — warehouse size (2X-Small … 4X-Large) controlling cluster size per query.
- **Scaling (min/max clusters)** — adds clusters for concurrency.
- **Auto-stop** — idle shutdown.
- **Query editor / saved queries** — SQL authoring with parameters.
- **Dashboards** — visualisations and widgets over queries; scheduled refresh.
- **Alerts** — notify when a query result meets a condition.
- **Result cache / disk cache** — speed repeated queries.
- **Query history / profile** — monitoring and tuning.
- **Genie / AI features** — natural-language querying on governed data.
- **Materialized views / streaming tables** — managed precomputation in SQL.
- **Connectors** — JDBC/ODBC, Python/Go/Node SQL connectors, REST statement API.

### 3. How it works, step by step
1. Create a warehouse: choose type (serverless for instant start), size, min/max clusters, auto-stop.
2. Users connect via the editor or BI tool; Unity Catalog enforces permissions.
3. A query is parsed and planned; Photon executes it on the warehouse cluster(s) reading Delta files with data skipping.
4. Results are cached; identical queries return from the result cache.
5. Under concurrency, extra clusters are added up to max and removed as load drops.
6. Dashboards run saved queries on schedule; alerts evaluate results and notify.
7. Admins review query history, profiles and cost.

### 4. Worked example
```sql
-- parameterised saved query
SELECT region, date_trunc('month', order_date) AS month, sum(amount) AS revenue
FROM main.gold.orders
WHERE order_date >= :start_date
GROUP BY ALL
ORDER BY month, region;

-- precompute for dashboards
CREATE MATERIALIZED VIEW main.gold.monthly_revenue
SCHEDULE EVERY 1 HOUR
AS SELECT region, date_trunc('month', order_date) month, sum(amount) revenue
   FROM main.gold.orders GROUP BY ALL;
```
Reading it: the dashboard queries `monthly_revenue`, which is refreshed hourly instead of scanning raw orders on every load. Query profile shows scanned bytes and cache hits; if bytes are high, cluster `orders` by `order_date`.

### 5. Under the hood
Warehouses use the same Photon engine as clusters but are tuned for SQL with intelligent workload management: queries are queued and cluster scaling is driven by queue length and run time. Serverless warehouses come from pre-warmed pools in Databricks' compute plane, giving start in seconds. Result caching keys on query text and data versions; it's invalidated when underlying tables change. Predictive I/O features speed selective reads on Delta without manual indexes.

### 6. Performance and design implications
- Use serverless or Pro for BI; Classic lacks some optimisations.
- Size up for complex queries; scale out (max clusters) for concurrency.
- Model gold tables for the BI queries (star schema, clustering on filter columns).
- Materialize heavy aggregates; avoid dashboards hitting raw tables.
- Set auto-stop low (5–10 min) to save cost.
- Restrict via warehouse permissions and query limits.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| Warehouse size / min-max clusters | performance vs concurrency | per workload |
| Auto-stop | cost control | always |
| `CREATE MATERIALIZED VIEW … SCHEDULE` | precompute | dashboards |
| Query parameters `:name` | reusable queries | self-service |
| Alerts | conditional notifications | KPIs |
| Query profile / history | tuning | slow queries |
| JDBC/ODBC / SQL connectors | BI/app access | integrations |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| SQL warehouse — BI/analyst workloads | Heavy Python/ML code (use clusters) |
| Serverless — spiky BI, fast start | Strict network control requirements |
| Materialized views — repeated aggregates | Need real-time results |

### 9. Common mistakes
- One big warehouse for everyone → noisy neighbours → separate by workload.
- Dashboards on raw big tables → slow, costly → gold tables/MVs.
- Long auto-stop → idle spend → short idle timeout.
- Over-scaling max clusters → runaway cost → cap and alert.
- Ignoring profile output → blind tuning → inspect scan bytes and spill.

### 10. 🎯 Interview kit
**30-second answer:** Databricks SQL provides SQL warehouses (serverless/pro/classic) running Photon over Delta tables governed by Unity Catalog, with editor, dashboards, alerts and BI connectors; scale size for query complexity and clusters for concurrency.

**Structure a longer answer:** warehouse choice → modelling gold tables → caching/MVs → concurrency → governance and cost.

**Likely follow-ups:** *Size vs scaling?* *Why serverless?* *Speed up a dashboard?*

**Signals interviewers look for:** matching workload to compute.

### 11. Check yourself
- [ ] Choose size and scaling for a 50-user dashboard.
- [ ] Create a scheduled materialized view.
- [ ] Explain result caching and invalidation.
- [ ] Say when to use clusters instead of a warehouse.
<!-- explainer:end -->

## References

- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Exploring Databricks SQL › Chapter 7. Exploring Databricks SQL
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Exploring Databricks SQL › Conclusion
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Exploring Databricks SQL › Designing Dashboards
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Exploring Databricks SQL › Creating SQL Warehouses
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Observability and Discoverability › Definition: Databricks AI/BI Dashboard
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 1: Fundamentals of Data Engineering › Databricks as a Unified Analytics Platform
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 1: Fundamentals of Data Engineering › Overview of Databricks
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Exploring Databricks SQL › Managing SQL Queries
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Q › S
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Mastering Relational Entities in Databricks › Databases in Databricks

