---
id: "TOOLS/Delta_Lake/05_Lakehouse_Architecture/Lakehouse_Architecture_Principles"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Lakehouse Architecture Principles

**L4 Advanced** · [↑ Lakehouse Architecture and Sharing](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** A lakehouse puts warehouse-style reliability, governance and SQL performance directly on open-format files in cheap object storage, so one copy of data serves BI, data science and streaming.

### 1. The big picture
Organisations used to run two systems: a data lake (cheap, flexible, ungoverned, weak consistency) and a data warehouse (reliable, fast SQL, expensive, mostly structured). That meant copies, pipelines between them, and conflicting numbers. The lakehouse collapses them by adding a **transactional metadata layer** (Delta Lake, Iceberg, Hudi) over files, plus catalog, governance and a performant engine.

### 2. Core concepts and vocabulary
- **Open table format** — a spec (Delta, Iceberg, Hudi) that adds transactions, schema and versioning to Parquet files.
- **Decoupled storage and compute** — data sits in object storage; elastic clusters/warehouses read it.
- **ACID on the lake** — atomic, consistent, isolated, durable commits through a log.
- **Unified batch and streaming** — same table is a streaming source/sink and a batch table.
- **Catalog / governance layer** — central metadata, access control, lineage, audit.
- **Schema enforcement and evolution** — reject bad writes, allow controlled change.
- **Direct file access** — ML tools read the same Parquet without export.
- **Data silo / data swamp** — the problems the architecture is meant to avoid.

### 3. How it works, step by step
1. **Storage**: cloud object store holds Parquet data and a transaction log (cheap, durable, scalable).
2. **Table format**: each table is files + log; writers commit atomically; readers get snapshot isolation.
3. **Compute**: engines (Spark, SQL warehouses, others) read via the format; compute scales up and down independently.
4. **Catalog and governance**: tables are registered, with permissions, row/column controls, lineage and audit.
5. **Pipelines**: ingest → refine (medallion) → serve, using batch and streaming interchangeably.
6. **Consumption**: BI over SQL endpoints, ML over DataFrames/files, apps via sharing or APIs.

| Concern | Lake | Warehouse | Lakehouse |
|---|---|---|---|
| Storage format | open files | proprietary | open files + log |
| Transactions | none | yes | yes |
| Data types | any | structured | any |
| Cost | low | high | low–medium |
| ML access | direct | export | direct |
| Governance | weak | strong | strong (via catalog) |

### 4. Worked example
```sql
-- One table, three workloads
CREATE TABLE sales.orders (id BIGINT, customer_id BIGINT, amount DECIMAL(12,2), ts TIMESTAMP)
USING DELTA;

-- BI: SQL aggregation
SELECT date(ts), sum(amount) FROM sales.orders GROUP BY date(ts);

-- Time travel / audit
SELECT * FROM sales.orders TIMESTAMP AS OF '2026-10-01';
```
```python
# ML: same table, no export
train = spark.table("sales.orders").toPandas()
# Streaming: same table as a source
stream = spark.readStream.table("sales.orders")
```
Reading it: analysts, a data scientist and a streaming job all read one governed copy; a schema-violating write is rejected; yesterday's state remains queryable. In a two-tier setup each of those would have required a separate copy and pipeline.

### 5. Under the hood
The key innovation is metadata, not storage: a log of file additions/removals gives atomic multi-file commits on stores that only offer per-object atomicity. Optimistic concurrency resolves competing writers. Statistics in the log enable file skipping, closing much of the performance gap to warehouses; caching and vectorised engines close the rest. Governance is enforced at the catalog/engine layer rather than file permissions, so direct file access must itself be controlled.

### 6. Performance and design implications
- Layout matters: compaction, clustering and statistics replace indexes and sort keys.
- Cloud storage latency favours large sequential reads over many small files.
- Design for separation: ingestion clusters differ from BI warehouses.
- Cost control comes from auto-scaling and auto-stop, lifecycle rules, and retention discipline.
- Choose one format as standard to avoid fragmenting the platform; use interoperability layers if multiple are needed.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `CREATE TABLE … USING DELTA` | table with log | any managed dataset |
| `OPTIMIZE`, `VACUUM` | layout and cleanup | scheduled maintenance |
| Constraints / schema enforcement | quality at write | all curated tables |
| Catalog grants | access control | governance |
| Time travel | audit and rollback | debugging, compliance |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Mixed BI + ML + streaming on shared data | Tiny, purely relational workload suited to a single database |
| Need open formats and avoiding lock-in | Strict ultra-low-latency OLTP |
| Large and growing semi-structured data | Team lacks capacity for governance and maintenance |

### 9. Common mistakes
- Treating the lakehouse as "a lake with Delta" without governance → swamp again → catalog and ownership from day one.
- Skipping maintenance → small files and slow queries → schedule OPTIMIZE/VACUUM.
- Multiple copies "for convenience" → drifting numbers → one source of truth plus views.
- Giving raw file access bypassing catalog rules → leaks → enforce via the governed layer.
- Over-engineering for scale not needed → cost → start simple.

### 10. 🎯 Interview kit
**30-second answer:** A lakehouse is open files in object storage plus a transactional table format and governed catalog, so one copy supports BI, ML and streaming with ACID guarantees and warehouse-class performance.

**Structure a longer answer:** clarify (workloads, governance) → what the lake and warehouse each lacked → mechanism (log, stats, decoupled compute) → trade-offs (maintenance, format choice) → scenario.

**Likely follow-ups:**
- *What makes it ACID on S3?* → the log and optimistic concurrency.
- *How is it fast without indexes?* → stats, skipping, clustering, caching.
- *Delta vs Iceberg vs Hudi?* → similar goals; ecosystem differences.

**Signals interviewers look for:** can explain why the metadata layer is the enabler.

### 11. Check yourself
- [ ] Contrast lake, warehouse and lakehouse on five dimensions.
- [ ] Explain how atomic commits work on object storage.
- [ ] List the layers of a lakehouse platform.
- [ ] Name two ways governance can be bypassed and prevented.
<!-- explainer:end -->

## References

- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — The Big Picture Designing and Implementing a Lakehouse Platform › Establishing Guiding Principles
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Lakehouse in the Real World › Delivering a Real-World Lakehouse
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Introduction to Lakehouse Architecture › Lakehouse Architecture Characteristics
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Key Takeaways › Book Conclusion
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — The Modern Governance Stack › The lakehouse architecture
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — The Big Picture Designing and Implementing a Lakehouse Platform › Data Ecosystem
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Lakehouse in the Real World › Chapter 8. Lakehouse in the Real World
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Lakehouse in the Real World › Estimation and Planning Phase
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Introduction to Lakehouse Architecture › Chapter 1. Introduction to Lakehouse Architecture
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Lakehouse in the Real World › Implementation and Test Phase

