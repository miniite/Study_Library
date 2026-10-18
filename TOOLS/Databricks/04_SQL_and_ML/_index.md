---
id: "TOOLS/Databricks/04_SQL_and_ML"
level: 3
type: "curriculum"
curriculum: "lakehouse"
---

# Databricks SQL and Machine Learning

**L3 Practitioner** · [↑ Databricks](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** The consumption side of the lakehouse: Databricks SQL serves analysts and BI on governed Delta tables, while MLflow carries data scientists from experiments to registered, deployed models on the same data.

### 1. The big picture
Pipelines produce gold tables; value comes when people and applications use them. Two audiences dominate: analysts who need fast, concurrent SQL and dashboards, and ML practitioners who need reproducible training and deployment. Both read the same Unity Catalog-governed Delta tables, which is what removes the old warehouse/ML-platform split.

### 2. Core concepts and vocabulary
- **SQL warehouse** — SQL compute (serverless/pro/classic).
- **Dashboard, alert, query** — Databricks SQL artifacts.
- **Materialized view** — precomputed gold aggregate.
- **MLflow experiment/run** — tracked training attempt.
- **Registered model / alias** — governed model version and its promotion label.
- **Model Serving** — real-time REST endpoint.
- **Feature table** — governed reusable features.
- **Unity Catalog** — shared governance for tables, models, dashboards.

### 3. How it works, step by step
1. Gold tables are built and governed in Unity Catalog.
2. **BI path**: analysts query through a SQL warehouse; dashboards and alerts run on schedule; BI tools connect via JDBC/ODBC.
3. **ML path**: data scientists build features from Delta, train with MLflow tracking, register the winner, promote with an alias.
4. Deployment: batch scoring writes predictions back to Delta (which BI then reads), or an endpoint serves online requests.
5. Monitoring and lineage connect tables → features → models → dashboards.

| Audience | Compute | Output | Lesson |
|---|---|---|---|
| Analysts/BI | SQL warehouse | dashboards, alerts | Databricks SQL |
| Data scientists | ML clusters / serverless | registered models, predictions | MLflow and ML |

### 4. Worked example
Churn use case:
- Feature table `main.ml.customer_features` built from silver orders.
- Train a classifier tracked in MLflow; register `main.ml.churn` and set alias `champion`.
- Nightly job scores customers with `spark_udf` and writes `main.gold.churn_scores`.
- A SQL dashboard on `churn_scores` joined to `dim_customer` shows risk by segment; an alert fires when high-risk count jumps.

Predictions flow back into the lakehouse, so analysts need no ML knowledge and all steps carry lineage.

### 5. Under the hood
Both paths share storage format (Delta), governance (Unity Catalog privileges, audit, lineage) and compute engines (Photon for SQL, Spark/GPU for ML). Model artifacts live in cloud storage with metadata in the registry; warehouses read Delta directly with data skipping. Writing predictions as tables is the integration seam.

### 6. Performance and design implications
- Model gold tables and materialized views for dashboard patterns.
- Separate warehouses by workload; separate clusters for training.
- Prefer batch scoring into tables for broad consumption.
- Govern models like tables: grants, aliases, audit.
- Keep feature logic single-sourced for training and serving.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| Warehouse size/scaling/auto-stop | SQL performance and cost | BI |
| Materialized views | precompute | dashboards |
| `mlflow` tracking + UC registry | model lifecycle | ML |
| Aliases | promotion | releases |
| Serving endpoints / batch UDF | inference | online vs bulk |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Batch predictions to tables | Per-request real-time needed |
| Serverless warehouse | Special network needs |
| Shared feature tables | One-off exploratory model |

### 9. Common mistakes
- Dashboards on raw tables → slow, costly → gold/MVs.
- Models untracked or unregistered → unreproducible → MLflow + UC.
- Separate feature code for training and serving → skew → feature tables.
- Mixing BI and heavy ML on one compute → contention → separate.
- No access control on models → leaks → UC grants.

### 10. 🎯 Interview kit
**30-second answer:** Analysts use SQL warehouses and dashboards over gold Delta tables; data scientists use MLflow for tracking, UC registry for versions and aliases, and either batch scoring into tables or serving endpoints. Everything shares Unity Catalog governance.

**Structure a longer answer:** gold data → BI path → ML path → integration via predictions table → governance and cost.

**Likely follow-ups:** *Batch or real-time?* *How do models get promoted?* *How secure is shared data?*

**Signals interviewers look for:** seeing BI and ML as one governed platform.

### 11. Check yourself
- [ ] Describe the churn flow end to end.
- [ ] Pick compute for BI vs training.
- [ ] Explain why predictions are written to Delta.
- [ ] Name governance controls for tables and models.
<!-- explainer:end -->

## In this section (study in order)

1. [Databricks SQL, Warehouses and Dashboards](<Databricks_SQL/_index.md>) (L4 Advanced)
2. [MLflow and Machine Learning on Databricks](<MLflow_and_ML/_index.md>) (L4 Advanced)

## References

- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Chapter 1. Getting Started with Databricks
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — H › M
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Observability and Discoverability › Definition: DatabricksIQ
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Conclusion › M
- *Databricks Lakehouse Platform Cookbook* — Alan L. Dennis — Preface
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 5: Data Quality and Validation › Implementing Automated Data Validation Processes in Databricks
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog and Compute › Implementing Governance: A Two-Part Problem
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Conclusion › D
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — What is Apache Spark › Spark SQL
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 7: Data Orchestration and Workflow Management › Implementing Logging and Alerting Mechanisms for Error Detection

