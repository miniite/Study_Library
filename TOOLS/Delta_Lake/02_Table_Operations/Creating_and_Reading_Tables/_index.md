---
id: "TOOLS/Delta_Lake/02_Table_Operations/Creating_and_Reading_Tables"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Creating and Reading Delta Tables

**L4 Advanced** · [↑ Working with Delta Tables](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Delta tables can be created by path or in the metastore using SQL, the DataFrame writer, or the `DeltaTable` builder, and read back by name, path, or at a past version.

### 1. The big picture
Creating a table fixes its schema, location, partitioning and properties, which live in the log's `metaData` action. Reading resolves the current snapshot (or a historical one) and scans only live files. Whether a table is *managed* (metastore owns the location) or *external* (you give a `LOCATION`) decides what `DROP TABLE` does to the data.

### 2. Core concepts and vocabulary
- **Managed table** — metastore controls the storage location; dropping deletes data.
- **External table** — `LOCATION` points at existing storage; dropping removes only the metadata.
- **Path-based table** — referenced as `` delta.`/path` `` with no catalog entry.
- **`DeltaTableBuilder`** — API for `create`, `createIfNotExists`, `replace` with columns, partitions, properties and comments.
- **`CREATE TABLE … AS SELECT` (CTAS)** — create and populate in one atomic statement.
- **`DESCRIBE DETAIL` / `DESCRIBE HISTORY`** — table-level metadata and the commit audit trail.

### 3. How it works, step by step
1. Issue a create (SQL, builder or `saveAsTable`).
2. Delta writes commit 0 with `protocol` + `metaData` (schema, partition columns, properties).
3. Any data load adds `add` actions in later commits.
4. A read builds a snapshot: last checkpoint + newer JSON commits → live files.
5. Filters prune partitions and files via statistics before Parquet is opened.

### 4. Worked example
```sql
CREATE TABLE IF NOT EXISTS sales (
  id BIGINT, customer STRING, amount DECIMAL(10,2), sale_date DATE)
USING DELTA
PARTITIONED BY (sale_date)
COMMENT 'Sales facts'
TBLPROPERTIES ('delta.appendOnly' = 'false');

DESCRIBE DETAIL sales;
SELECT * FROM sales VERSION AS OF 3;
```
```python
from delta.tables import DeltaTable
(DeltaTable.createIfNotExists(spark)
   .tableName("sales").addColumn("id", "BIGINT")
   .addColumn("amount", "DECIMAL(10,2)").execute())
dt = DeltaTable.forName(spark, "sales")
dt.toDF().show()
```
`DESCRIBE DETAIL` returns format, location, number of files, size, partition columns and the min reader/writer versions.

### 5. Under the hood
Creating an empty table writes only the log, no Parquet files. Creating on an existing non-empty Delta path with a *different* schema fails, because the log is the source of truth. Schema is stored as JSON in `metaData.schemaString`; partition values live in each `add` action, not in file contents, which is why partition columns are cheap to filter.

### 6. Performance and design implications
- Choose partitions only for low-cardinality columns that are filtered often; prefer clustering for the rest.
- Read with explicit column lists to benefit from Parquet column pruning.
- Reading a path without a catalog loses table-level properties only if they are not in the log — they are, so behaviour matches.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `CREATE TABLE … USING DELTA` | Declare table | Standard creation |
| `CREATE OR REPLACE TABLE` | Atomically replace schema and data | Rebuilds with history preserved |
| `CONVERT TO DELTA parquet.\`path\`` | Adopt existing Parquet | Migrating a lake |
| `CLONE` | Shallow/deep copy | Test copies, backups |
| `DESCRIBE DETAIL / HISTORY` | Inspect | Debugging |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| External table for shared storage | You want drop to clean up data |
| Managed table in a governed catalog | Storage must stay under external control |
| CTAS for derived tables | Needing precise schema and constraints (declare explicitly) |

### 9. Common mistakes
- `DROP TABLE` on a managed table expecting data to remain → data deleted → use external for shared data.
- Over-partitioning by high-cardinality columns → many tiny files → cluster instead.
- Writing Parquet directly into a Delta directory → files not in the log, invisible → write through Delta.

### 10. 🎯 Interview kit
**30-second answer:** Create with SQL, DataFrame writer or the builder; the schema and properties go into the log's metaData action, and reads resolve a snapshot of live files.
**Likely follow-ups:** *Managed vs external?* → who owns storage lifecycle. *Empty table on disk?* → only `_delta_log`.
**Signals interviewers look for:** knowing metadata lives in the log and the drop semantics.

### 11. Check yourself
- [ ] Create a partitioned table with the builder and inspect it with `DESCRIBE DETAIL`.
- [ ] Explain managed vs external drop behaviour.
- [ ] Read a table by name, path and version.
<!-- explainer:end -->

## References

- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Basic Operations on Delta Tables › Chapter 3. Basic Operations on Delta Tables
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Basic Operations on Delta Tables › Creating a Delta Table
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Basic Operations on Delta Tables › Reading a Delta Table
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Basic Operations on Delta Tables › Creating a Delta Table with the DeltaTableBuilder API
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Basic Operations on Delta Tables › The DESCRIBE Statement
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Managing Data with Delta Lake › Creating Tables
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Operations on Streaming Data › Streaming Examples
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Getting Started with Delta Lake › Create a Spark instance with the builder\
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Essential Delta Lake Operations › Python
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Essential Delta Lake Operations › Loading Data into a Delta Lake Table

