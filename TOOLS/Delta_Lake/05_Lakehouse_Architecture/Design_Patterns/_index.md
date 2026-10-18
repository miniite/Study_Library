---
id: "TOOLS/Delta_Lake/05_Lakehouse_Architecture/Design_Patterns"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Successful Lakehouse Design Patterns

**L4 Advanced** · [↑ Lakehouse Architecture and Sharing](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** A handful of repeatable Delta patterns — incremental ingestion, upsert/CDC apply, SCD history, deduplication, slice reprocessing and quality quarantine — cover most lakehouse pipelines.

### 1. The big picture
Once the table format gives ACID, streaming and time travel, pipeline design becomes choosing among known patterns. Using them consistently makes pipelines idempotent, replayable and cheap to run. This lesson catalogues the patterns and when each applies; the mechanics of each primitive (MERGE, CDF, streaming options, retention) are in sibling lessons.

### 2. Core concepts and vocabulary
- **Idempotent pipeline** — rerunning gives the same result, no duplicates.
- **Incremental load** — process only data new since last run (watermark, checkpoint or CDF).
- **Upsert (MERGE)** — update existing keys, insert new ones.
- **SCD Type 1 / Type 2** — overwrite attributes vs keep history rows with validity ranges.
- **Medallion** — bronze/silver/gold layering.
- **Quarantine** — table for rows failing quality rules.
- **Backfill / reprocess** — recompute a historical slice.
- **Sequence column** — ordering field used to pick the latest change per key.

### 3. How it works, step by step — the patterns
1. **Incremental ingestion**: land files, ingest with Auto Loader/streaming + checkpoint into bronze; no custom bookkeeping.
2. **Deduplicate**: within a batch, keep the latest row per key by sequence (`row_number()` or `dropDuplicates`); across batches, `MERGE` on the key.
3. **CDC apply**: read change feed (from source system or a Delta CDF), keep latest per key, `MERGE` with `WHEN MATCHED AND op='D' THEN DELETE`.
4. **SCD Type 2**: on change, close the current row (`end_date`, `is_current=false`) and insert a new current row — typically in one `MERGE` using a union of "new versions" and "updates to close".
5. **Slice reprocessing**: recompute a partition/day and replace atomically with `replaceWhere`; the rest of the table stays untouched.
6. **Quality quarantine**: split a batch into valid/invalid; append valid rows to silver, invalid rows plus reason to a rejects table; alert on rate.
7. **Compaction & retention**: scheduled `OPTIMIZE`/`VACUUM` aligned with time travel needs.
8. **Sharing & serving**: gold tables or views exposed via SQL endpoints or Delta Sharing.

| Pattern | Main primitive | Failure it prevents |
|---|---|---|
| Incremental ingest | streaming + checkpoint | missed or double-loaded files |
| Dedup | window/MERGE | duplicate keys |
| CDC apply | MERGE/CDF | stale targets |
| SCD2 | MERGE | lost history |
| Slice reprocess | replaceWhere | full-table rewrites |
| Quarantine | split + rejects | silent data loss |

### 4. Worked example
```sql
-- SCD Type 2 for dim_customer, source = staged changes
MERGE INTO dim_customer t
USING (
  SELECT s.customer_id AS merge_key, s.* FROM changes s
  UNION ALL
  SELECT NULL, s.* FROM changes s
  JOIN dim_customer d ON d.customer_id = s.customer_id AND d.is_current AND d.tier <> s.tier
) u
ON t.customer_id = u.merge_key AND t.is_current
WHEN MATCHED AND t.tier <> u.tier THEN UPDATE SET is_current = false, end_date = u.change_date
WHEN NOT MATCHED THEN INSERT (customer_id, tier, start_date, end_date, is_current)
  VALUES (u.customer_id, u.tier, u.change_date, NULL, true);
```
How to read it: changed customers appear twice in the source — once with their key (to close the old row) and once with a NULL key (so the insert branch creates the new current row). Unchanged customers are not in the result set, so nothing is rewritten.

### 5. Under the hood
These patterns lean on three Delta guarantees: atomic commits (no half-applied batches), serialisable/optimistic concurrency (conflicting merges fail rather than corrupt), and log-based streaming offsets (exact resume). MERGE rewrites only files containing matched rows, so keying the target (clustering by the join key) keeps cost proportional to change volume. Idempotency comes from either deterministic keys (MERGE) or transaction ids (`txnAppId`/`txnVersion`).

### 6. Performance and design implications
- Merge cost scales with the number of target files touched; add selective join conditions (e.g. date) to prune.
- Dedup before merge — duplicate source keys fail the merge.
- Prefer append plus later compaction for high-rate bronze; reserve MERGE for silver.
- Reprocess by slice, not by table.
- Monitor rejects ratio; a spike signals upstream change.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `MERGE INTO` | upsert/delete/SCD | silver, dimensions |
| `replaceWhere` | atomic slice replace | backfills |
| `readChangeFeed` | row-level changes | incremental propagation |
| `dropDuplicates`, `row_number()` | dedupe | before merge |
| Constraints (`CHECK`, `NOT NULL`) | enforce quality | curated tables |
| `OPTIMIZE`/`VACUUM` | maintenance | scheduled |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| SCD2 — history queries needed | Only current state matters (use SCD1) |
| Streaming incremental — continuous freshness | Daily batch is enough; `availableNow` is cheaper |
| Quarantine — need auditability | Rejecting silently is acceptable (rarely) |

### 9. Common mistakes
- Non-idempotent loads (blind append of reruns) → duplicates → MERGE on a business key.
- Merging without dedupe → "multiple matches" error → pick latest by sequence first.
- Rebuilding whole tables for a one-day fix → cost → `replaceWhere`.
- SCD2 without a sequence/time ordering → wrong "current" row → order by change timestamp.
- No monitoring of rejects → silent quality decay.

### 10. 🎯 Interview kit
**30-second answer:** Make pipelines incremental and idempotent: streaming/Auto Loader for ingestion, dedupe then MERGE for upserts and CDC, MERGE for SCD2, `replaceWhere` for reprocessing slices, and a quarantine table for bad rows.

**Structure a longer answer:** clarify (freshness, history needs) → pattern selection → mechanism → trade-offs → scenario (customer dimension with CDC).

**Likely follow-ups:**
- *How to avoid duplicates on retry?* → MERGE or txn ids.
- *SCD1 vs SCD2?* → overwrite vs history.
- *Backfill safely?* → slice replace with predicate check.

**Signals interviewers look for:** idempotency thinking, correct merge hygiene.

### 11. Check yourself
- [ ] Implement dedupe + MERGE for a CDC feed with deletes.
- [ ] Explain the duplicate-row trick used in SCD2 merge.
- [ ] Choose a pattern for a late-arriving correction to last Tuesday.
- [ ] Design a quarantine flow with an alert metric.
<!-- explainer:end -->

## References

- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Chapter 9. Lakehouse of the Future › Warehouse to Lakehouse: What's Next?
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Introduction to Lakehouse Architecture › Lakehouse Architecture: A New Pattern
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Traditional Architectures and Modern Data Platforms › Lakehouse architecture
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — J
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — The Big Picture Designing and Implementing a Lakehouse Platform › Design References
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Traditional Architectures and Modern Data Platforms › Key Takeaways
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Successful Design Patterns › Chapter 11. Successful Design Patterns
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Introduction to Lakehouse Architecture › Compute layer
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Successful Design Patterns › Coordinating Complex Systems
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Key Takeaways

