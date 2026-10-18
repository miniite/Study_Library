---
id: "TOOLS/Databricks/02_Data_Engineering_Pipelines/Batch_ETL_and_Transformations"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Batch ETL and Transformations

**L4 Advanced** · [↑ Data Engineering Pipelines on Databricks](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Batch ETL on Databricks reads from sources, transforms with Spark SQL/DataFrames, and writes idempotently to Delta — the craft is in making each run incremental, restartable and cheap.

### 1. The big picture
Despite streaming's appeal, most pipelines are scheduled batch jobs: load increments, clean, join, aggregate, publish. On Databricks these run as notebook or Python/SQL tasks on job compute, writing Delta tables across medallion layers. Good batch design focuses on the load pattern (full vs incremental), idempotency, and Spark-friendly transformations.

### 2. Core concepts and vocabulary
- **ETL / ELT** — transform before vs after loading; lakehouses lean ELT inside Delta.
- **Full refresh vs incremental** — reload everything vs only new/changed data.
- **Watermark column** — `updated_at`/ID high-water mark for incremental pulls.
- **Idempotent write** — rerun yields same result (overwrite partition, MERGE).
- **Narrow vs wide transformations** — no shuffle (filter, select) vs shuffle (join, groupBy).
- **CTAS** — `CREATE TABLE AS SELECT`.
- **Window function** — computation over partitions (ranking, running totals).
- **Data cleaning** — null handling, type casts, dedupe, standardisation.
- **Reconciliation** — row/aggregate comparison between source and target.

### 3. How it works, step by step
1. **Extract**: read source tables/files/JDBC; push filters (date, watermark) to the source.
2. **Validate**: schema, nulls, ranges; route failures to a rejects table.
3. **Transform**: cast types, standardise, dedupe (`row_number`), enrich with joins, aggregate.
4. **Load** idempotently: `replaceWhere` for a partition/day, `MERGE` for keyed upserts, or append with dedupe.
5. **Optimise**: compact files, update stats as needed.
6. **Verify**: reconciliation counts and checksums; log run metadata.
7. **Schedule** as a Workflows job with retries and alerts.

### 4. Worked example
```python
from pyspark.sql import functions as F, Window

last = spark.table("main.ops.watermarks").where("tbl='orders'").first()["ts"]
src = (spark.read.table("main.bronze.orders").where(F.col("_ingested_at") > last))

w = Window.partitionBy("order_id").orderBy(F.col("updated_at").desc())
clean = (src.withColumn("rn", F.row_number().over(w)).where("rn=1").drop("rn")
            .withColumn("amount", F.col("amount").cast("decimal(12,2)"))
            .where("amount IS NOT NULL"))

clean.createOrReplaceTempView("batch")
spark.sql("""MERGE INTO main.silver.orders t USING batch s ON t.order_id = s.order_id
             WHEN MATCHED THEN UPDATE SET * WHEN NOT MATCHED THEN INSERT *""")

spark.sql(f"UPDATE main.ops.watermarks SET ts = current_timestamp() WHERE tbl='orders'")
```
Reading it: only rows newer than the watermark are read; duplicates collapse to the latest; MERGE makes the load rerunnable. (Update the watermark only after the merge succeeds, ideally using the max `_ingested_at` actually processed.)

### 5. Under the hood
Narrow transformations are pipelined within a stage; wide ones trigger a shuffle and stage boundary. Catalyst optimises the plan (predicate pushdown, column pruning, join reordering) and Photon accelerates execution. Reading Delta uses file statistics to skip files. Writes create new files and a single atomic commit, so downstream readers never see partial loads. Adaptive Query Execution adjusts partitions and join strategies at runtime.

### 6. Performance and design implications
- Select only needed columns, filter early, avoid UDFs where built-ins exist.
- Broadcast small dimensions in joins.
- Avoid `collect()` and Python loops over rows.
- Control output file size (`OPTIMIZE`, optimised writes).
- Prefer SQL/DataFrame APIs over RDDs; use Pandas API or pandas UDFs only when needed.
- Measure with the Spark UI: skew, spills, shuffle sizes.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `MERGE INTO` | upsert | keyed incremental loads |
| `replaceWhere` / `INSERT OVERWRITE` | replace slice | daily partitions |
| `CREATE TABLE AS SELECT` | build table | one-off/full refresh |
| `broadcast()` hint | avoid shuffle join | small dimension |
| `OPTIMIZE` | compaction | after loads |
| `spark.sql.shuffle.partitions` / AQE | shuffle tuning | large aggregations |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Incremental — large sources, small change volume | Source lacks reliable change markers (do full or CDC) |
| Full refresh — small tables, simplicity | Table large and refresh frequent |
| SQL — transformations are relational | Complex procedural logic better in Python modules |

### 9. Common mistakes
- Appending reruns → duplicates → MERGE/replaceWhere.
- Updating watermark before the write succeeds → data loss on failure → update after.
- Joining skewed keys without handling → stragglers → salting/AQE skew join.
- UDFs for simple logic → slow → built-in functions.
- No reconciliation → undetected drift → compare counts.

### 10. 🎯 Interview kit
**30-second answer:** Read an increment using a watermark, validate and clean it, dedupe, then load idempotently with MERGE or replaceWhere into Delta, and reconcile. Tune by pushing filters, pruning columns, broadcasting small tables and compacting outputs.

**Structure a longer answer:** clarify freshness/volume → load pattern → transformations → idempotency → performance → monitoring.

**Likely follow-ups:** *Full vs incremental?* *How avoid duplicates?* *Handle skew?*

**Signals interviewers look for:** idempotency and restartability.

### 11. Check yourself
- [ ] Implement a watermark-based incremental load.
- [ ] Explain why watermark updates come last.
- [ ] Identify wide transformations in a query.
- [ ] Pick overwrite vs MERGE for three tables.
<!-- explainer:end -->

## References

- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Transforming Data with Apache Spark › Chapter 4. Transforming Data with Apache Spark
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Transforming Data with Apache Spark › Performing Advanced ETL Transformations
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Transforming Data with Apache Spark › Conclusion
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Transforming Data with Apache Spark › Mastering Join Operations in Spark SQL
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Batch and Real-Time Processing in Databricks › Working with batch processing
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Transforming Data with Apache Spark › Developing SQL UDFs
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Transforming Data with Apache Spark › Changing Data Perspectives
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Introduction to Lakehouse Architecture › ETL/ELT workloads
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Transforming Data with Apache Spark › Exploring Set Operations in Spark SQL
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Transforming Data with Apache Spark › Leveraging the explode Function

