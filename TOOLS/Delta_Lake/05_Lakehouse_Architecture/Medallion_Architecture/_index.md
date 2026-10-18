---
id: "TOOLS/Delta_Lake/05_Lakehouse_Architecture/Medallion_Architecture"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Medallion Architecture: Bronze, Silver, Gold

**L4 Advanced** · [↑ Lakehouse Architecture and Sharing](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** The medallion architecture organises a lakehouse into bronze (raw), silver (cleaned, conformed) and gold (business-ready) Delta layers, so data quality improves step by step and each layer can be tuned for its own purpose.

### 1. The big picture
Dumping everything into one lake produces a swamp; transforming everything at ingestion loses the raw record. The medallion pattern keeps both: an immutable raw copy for replay and audit, a cleaned layer for reuse, and curated layers for consumption. Because each layer is a Delta table, you get ACID writes, time travel and streaming between layers for free.

### 2. Core concepts and vocabulary
- **Bronze** — raw, append-mostly copy of source data plus ingestion metadata (source file, load time). Schema-on-read tolerant.
- **Silver** — validated, deduplicated, typed and conformed data; enterprise "single version of truth" at the entity level.
- **Gold** — aggregated or modelled data for specific consumers: dimensional models, feature tables, KPIs.
- **Incremental processing** — each layer processes only new/changed data from the previous one.
- **Data contract / expectations** — quality rules checked at layer boundaries.
- **Quarantine table** — place for records failing validation.
- **Reprocessing** — rebuilding downstream layers from bronze after fixing logic.

### 3. How it works, step by step
1. **Ingest to bronze** with minimal transformation: keep all columns, add `_ingested_at`, `_source_file`; use append and Auto Loader/streaming.
2. **Clean to silver**: parse types, drop or quarantine bad rows, deduplicate on business key, apply `MERGE` for CDC, conform codes and join reference data.
3. **Model to gold**: build star schemas, aggregates, feature tables per domain or use case.
4. **Orchestrate** with streaming (`availableNow` or continuous), Delta Live Tables or jobs; pass data between layers incrementally, optionally via change data feed.
5. **Govern**: apply access control per layer (restrict bronze, open gold), record lineage, and set retention per layer.
6. **Monitor quality** with expectations and row-count reconciliation between layers.

| Layer | Optimise for | Typical writes | Typical readers |
|---|---|---|---|
| Bronze | write throughput, fidelity | append | engineers |
| Silver | correctness, reuse | merge/upsert | engineers, data scientists |
| Gold | read speed | overwrite/merge aggregates | BI, ML, apps |

### 4. Worked example
```python
# bronze: raw JSON as-is
(spark.readStream.format("cloudFiles").option("cloudFiles.format", "json")
   .load("/landing/orders")
   .withColumn("_ingested_at", F.current_timestamp())
   .writeStream.option("checkpointLocation", "/chk/b").toTable("bronze.orders"))
```
```sql
-- silver: clean + dedupe
CREATE OR REPLACE TABLE silver.orders AS
SELECT order_id, CAST(amount AS DECIMAL(12,2)) amount, CAST(order_ts AS TIMESTAMP) order_ts, customer_id
FROM (SELECT *, row_number() OVER (PARTITION BY order_id ORDER BY _ingested_at DESC) rn FROM bronze.orders)
WHERE rn = 1 AND amount IS NOT NULL;

-- gold: business aggregate
CREATE OR REPLACE TABLE gold.daily_sales AS
SELECT date(order_ts) AS day, sum(amount) AS revenue, count(*) AS orders
FROM silver.orders GROUP BY date(order_ts);
```
In production silver and gold would be incremental (streaming or `MERGE`) instead of full rebuilds. Reading it: if gold looks wrong, you can trace through silver back to the exact raw row in bronze and replay.

### 5. Under the hood
The pattern relies on Delta features: atomic commits so downstream never reads partial loads; streaming reads that follow the log; `MERGE` for upserts; time travel to compare layer states; CDF to propagate updates and deletes. Layers are logical, not rigid: you may have several silver steps, or skip gold for exploratory work. Schema evolution is typically permissive in bronze and strict in silver/gold.

### 6. Performance and design implications
- Bronze: small appends are fine; compact on a schedule. Silver: cluster on the merge key. Gold: compact and cluster on dashboard filters.
- Retention per layer: long in bronze (replay) but cheap (compress, tier), shorter in gold (rebuildable).
- Avoid copying the same logic into several gold tables — push shared cleaning into silver.
- Cost grows with layers; each extra layer must earn its keep.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| Auto Loader / streaming append | ingest to bronze | continuous file ingestion |
| `MERGE INTO` | upsert in silver | CDC, dedupe |
| `delta.enableChangeDataFeed` | propagate row changes | silver → gold |
| Expectations / constraints | enforce quality | layer boundaries |
| `OPTIMIZE`, `VACUUM` | maintenance | per layer schedule |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Multiple consumers need trusted, reusable data | Small one-off analysis where three layers add overhead |
| Replay and audit of raw data matter | Raw data is sensitive and cannot be retained in bronze |
| Teams want separate ownership by layer | Excess layering creates latency and duplicated storage |

### 9. Common mistakes
- Cleaning in bronze → raw record lost → keep bronze faithful.
- Business logic in silver → rigid, hard to reuse → silver = technical cleaning, gold = business meaning.
- No quarantine → bad rows silently dropped → route to a rejects table.
- Full rebuilds of large gold tables → slow, costly → go incremental.
- Open access to bronze → PII exposure → restrict by layer.

### 10. 🎯 Interview kit
**30-second answer:** Bronze is raw and replayable, silver is cleaned and conformed, gold is curated for consumers. Delta provides ACID, streaming and time travel so each hop is incremental and auditable.

**Structure a longer answer:** clarify (consumers, quality needs) → layer responsibilities → mechanism (streaming, MERGE, CDF) → trade-offs (latency, storage) → scenario (orders pipeline).

**Likely follow-ups:**
- *Where do you dedupe?* → silver.
- *How do you fix a bug in silver logic?* → reprocess from bronze.
- *Is it always three layers?* → no, adapt.

**Signals interviewers look for:** clear separation of responsibilities and incremental design.

### 11. Check yourself
- [ ] Assign five transformations to the right layer.
- [ ] Design a quarantine path for invalid rows.
- [ ] Explain how to replay after a silver bug.
- [ ] Suggest layer-specific maintenance and access rules.
<!-- explainer:end -->

## References

- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Incremental Data › The layered approach
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Batch and Real-Time Processing in Databricks › Batch ETL process demo
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Incremental Data › Establishing the bronze layer
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Incremental Data › Medallion Architecture
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Architecting Your Lakehouse › Exploring the Bronze Layer
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — DLT Expectations › Bronze layer
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 2: Mastering Delta Tables in Databricks › Key Terms
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Architecting Your Lakehouse › Exploring the Gold Layer
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Incremental Data › Building Medallion Architectures
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Putting It All Together › The Bronze Layer (Raw Data)

