---
id: "TOOLS/Delta_Lake/05_Lakehouse_Architecture"
level: 3
type: "curriculum"
curriculum: "lakehouse"
---

# Lakehouse Architecture and Sharing

**L3 Practitioner** · [↑ Delta Lake](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** A lakehouse built on Delta layers raw, cleaned and curated tables (medallion), applies consistent quality rules, and shares data openly through Delta Sharing.

### 1. The big picture
Delta Lake is a table format; a lakehouse is an architecture. The architecture question is how data moves from raw landing to business-ready tables, who owns each stage, how quality is enforced, and how data leaves the platform. The community answer is the **medallion architecture** — bronze (raw, minimally touched), silver (validated, cleaned, conformed), gold (aggregated, business-facing) — implemented as Delta tables connected by batch or streaming jobs, with ACID transactions making each hop safe to retry.

This area covers the principles behind a lakehouse, the medallion pattern in detail, reusable design patterns for cost and ingestion, and **Delta Sharing**, the open protocol for giving other organisations or platforms read access without copying data.

### 2. Core concepts and vocabulary
- **Lakehouse** — open file formats on cheap object storage plus a transactional metadata layer, serving BI, ETL, streaming and ML from one copy.
- **Medallion architecture** — bronze/silver/gold multi-hop refinement.
- **Bronze** — raw ingestion, append-only, schema-on-read tolerant, keeps lineage back to source.
- **Silver** — deduplicated, validated, typed, joined reference data.
- **Gold** — aggregates and dimensional models for consumption.
- **Data contract / expectation** — declared quality rule that data must satisfy to move forward.
- **Delta Sharing** — open REST-based protocol for sharing live Delta tables with recipients on any platform.
- **Provider / recipient** — the data owner and the consumer in Delta Sharing.

### 3. How it works, step by step
1. Sources land into **bronze** with minimal transformation; bad records are kept (permissive mode, quarantine column) rather than dropped.
2. Jobs validate, deduplicate and conform data into **silver**, enforcing schema and constraints.
3. Business logic and aggregations produce **gold** tables or marts.
4. Each hop is incremental (streaming or `availableNow`) so only new commits are processed.
5. For external consumers, the provider creates a *share* of tables; recipients get credentials and read them through a Sharing client, with no copying of data files.

### 4. Worked example
```sql
-- silver: validated, deduplicated orders
CREATE OR REPLACE TABLE silver.orders AS
SELECT * EXCEPT (rn) FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY ingest_ts DESC) rn
  FROM bronze.orders_raw
  WHERE order_id IS NOT NULL
) WHERE rn = 1;

ALTER TABLE silver.orders ADD CONSTRAINT positive_total CHECK (total >= 0);
```
Any batch violating `positive_total` fails atomically, and the bronze layer still holds the original rows to reprocess after a fix.

### 5. Under the hood
Replayability is the key property: because bronze is immutable raw data and Delta versions every table, any downstream table can be rebuilt deterministically. Delta Sharing uses short-lived pre-signed URLs to the Parquet files in the provider's storage; the server authorises and returns file lists plus statistics.

### 6. Performance and design implications
- Keep bronze append-only and cheap; push expensive logic to silver/gold.
- Use incremental processing and partition/cluster gold tables for query patterns.
- Share gold, not bronze: governance is easier at curated boundaries.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `CHECK` constraints / expectations | Enforce data quality | Silver entry gate |
| `availableNow` streaming | Incremental hop | Scheduled medallion jobs |
| `CREATE SHARE` / `CREATE RECIPIENT` | Delta Sharing setup (Databricks SQL) | External data distribution |
| `delta.enableChangeDataFeed` | Propagate row changes | Silver→gold incremental |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Three layers for multiple consumers and audit | Tiny project where layers only add overhead |
| Delta Sharing for cross-org read access | Recipients need write access or sub-second latency |

### 9. Common mistakes
- Dropping bad rows in bronze → lost evidence → quarantine instead.
- Gold sprawl: many near-duplicate marts → inconsistent numbers → govern ownership and definitions.
- Sharing raw tables externally → leaks and support burden → share curated data.

### 10. 🎯 Interview kit
**30-second answer:** The lakehouse unifies lake and warehouse using Delta tables; medallion layers progressively refine data from raw to business-ready, each hop atomic and replayable; Delta Sharing exposes curated data openly.

**Structure a longer answer:** clarify → core mechanism → trade-offs → close with a real scenario.

**Likely follow-ups:**
- *Why keep bronze?* → Replay, audit, reprocess after logic fixes.
- *Where do you enforce quality?* → At silver entry with constraints/expectations.
- *How is Delta Sharing secure?* → Token auth plus short-lived signed URLs.

**Signals interviewers look for:** you tie layers to guarantees, not just names.

### 11. Check yourself
- [ ] Sketch a medallion pipeline for clickstream data and name the contents of each layer.
- [ ] Explain what makes each hop re-runnable.
- [ ] Describe how a recipient reads a shared table without a copy.
<!-- explainer:end -->

## In this section (study in order)

1. [Lakehouse Architecture Principles](<Lakehouse_Architecture_Principles/_index.md>) (L4 Advanced)
2. [Medallion Architecture: Bronze, Silver, Gold](<Medallion_Architecture/_index.md>) (L4 Advanced)
3. [Successful Lakehouse Design Patterns](<Design_Patterns/_index.md>) (L4 Advanced)
4. [Delta Sharing](<Delta_Sharing/_index.md>) (L4 Advanced)

## References

- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — The Evolution of Data Architectures › The Medallion Architecture
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Putting It All Together › The Complete Lakehouse
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Storage The Heart of the Lakehouse › Sharing Features
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Putting It All Together › Medallion Architecture
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Architecting Your Lakehouse › Chapter 9. Architecting Your Lakehouse
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Architecting Your Lakehouse › The Medallion Architecture
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Architecting Your Lakehouse › Streaming Medallion Architecture
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — The Big Picture Designing and Implementing a Lakehouse Platform › Design References

