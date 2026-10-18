---
id: "TOOLS/Delta_Lake/02_Table_Operations/Schema_Enforcement_and_Evolution"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Schema Enforcement and Evolution

**L4 Advanced** · [↑ Working with Delta Tables](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Delta rejects writes whose schema does not match the table (enforcement), and changes the table schema only when you explicitly allow it (evolution).

### 1. The big picture
Parquet lakes silently accept any file shape, so schemas drift until queries break. Delta checks every write against the schema in the log. This protects downstream consumers, while evolution options let a table grow deliberately — new columns arrive, types widen — as a recorded, versioned change.

### 2. Core concepts and vocabulary
- **Schema enforcement** — writes that add unknown columns, change types, or violate nullability fail.
- **Schema evolution** — table schema updated as part of a write (`mergeSchema`, `overwriteSchema`, `autoMerge`).
- **`mergeSchema`** — append/merge new columns from the source into the table schema.
- **`overwriteSchema`** — replace schema together with data on overwrite.
- **Explicit changes** — `ALTER TABLE ADD/RENAME/DROP COLUMN`.
- **Column mapping** — decouples logical names from Parquet names, enabling rename/drop without rewrites.

### 3. How it works, step by step
1. A write arrives with a DataFrame schema.
2. Delta compares it to the table schema: extra columns, type mismatches and case differences are checked.
3. Missing source columns are allowed (filled with null) unless the column is NOT NULL.
4. Mismatch without evolution enabled → `AnalysisException`, no commit.
5. With evolution, a new `metaData` action is committed along with the data.

### 4. Worked example
```python
new_df = spark.createDataFrame([(1, "a", "gold")], ["id", "name", "tier"])

# fails: 'tier' not in table
new_df.write.format("delta").mode("append").saveAsTable("customers")

# allowed with evolution
(new_df.write.format("delta").mode("append")
   .option("mergeSchema", "true").saveAsTable("customers"))
```
```sql
ALTER TABLE customers ADD COLUMNS (region STRING AFTER name);
ALTER TABLE customers SET TBLPROPERTIES ('delta.columnMapping.mode' = 'name');
ALTER TABLE customers RENAME COLUMN name TO full_name;
SET spark.databricks.delta.schema.autoMerge.enabled = true;  -- for MERGE
```
Old rows read as `null` for `tier`; no data files are rewritten.

### 5. Under the hood
Evolution is a metadata-only commit for adds. Dropping or renaming without column mapping would need a rewrite, because Parquet files reference physical column names; column mapping stores IDs/physical names in the schema so a rename is metadata only. It raises the protocol to reader 2 / writer 5. Type changes allowed implicitly are limited (e.g. widening with type-widening feature); arbitrary changes require a rewrite with `overwriteSchema`.

### 6. Performance and design implications
- Evolution on append is cheap; dropping a column logically does not reclaim space until files are rewritten.
- Auto-merge in MERGE can silently widen schemas from sloppy sources — gate it.
- Streaming reads of a table that evolves may need a schema-tracking location.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `option("mergeSchema","true")` | Add new columns on write | Controlled drift |
| `option("overwriteSchema","true")` | Replace schema on overwrite | Redesign |
| `schema.autoMerge.enabled` | Evolve during MERGE | Trusted sources only |
| `ALTER TABLE ADD/RENAME/DROP COLUMN` | Explicit changes | Reviewed migrations |
| `delta.columnMapping.mode` | Metadata-only rename/drop | Frequent changes |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Enforcement by default | Raw landing zone that must accept anything |
| `mergeSchema` for additive changes | Sources can introduce typos as new columns |
| Column mapping for renames | Readers on old protocol |

### 9. Common mistakes
- Turning on autoMerge globally → bad columns pollute tables → enable per job.
- Expecting renames to work without column mapping → error → enable mapping first.
- Overwriting with a new schema without `overwriteSchema` → failure → set the option deliberately.

### 10. 🎯 Interview kit
**30-second answer:** Delta validates each write against the log's schema and rejects mismatches; evolution is opt-in via mergeSchema, overwriteSchema, autoMerge or ALTER TABLE, and is committed as a metadata change.
**Likely follow-ups:** *Missing columns in the source?* → nulls if nullable. *Rename cost?* → free with column mapping.
**Signals interviewers look for:** why enforcement beats schema-on-read, and the protocol impact of column mapping.

### 11. Check yourself
- [ ] Trigger an enforcement failure and fix it with mergeSchema.
- [ ] Explain why rename needs column mapping.
- [ ] Describe what the log records for an evolution.
<!-- explainer:end -->

## References

- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Introduction to Lakehouse Architecture › Schema enforcement and evolution
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Schema Handling › Conclusion
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Maintaining Your Delta Lake › Schema Enforcement and Evolution
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Schema Handling › Schema Enforcement Example
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Schema Handling › Schema Evolution
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Schema Handling › Adding a Column
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Maintaining Your Delta Lake › Alternatives to Automatic Schema Evolution
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Introduction to Lakehouse Architecture › Schema evolution
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Schema Handling › Explicit Schema Updates
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 2: Mastering Delta Tables in Databricks › Leveraging Delta Lake for Schema Evolution

