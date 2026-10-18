---
id: "TOOLS/Delta_Lake/02_Table_Operations/Generated_Columns_and_Constraints"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Generated Columns, Constraints and Identity

**L4 Advanced** · [↑ Working with Delta Tables](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Delta enforces data quality at write time with NOT NULL and CHECK constraints, and derives values automatically with generated and identity columns.

### 1. The big picture
A lake without rules accumulates bad data. Delta lets you declare rules on the table so any writer, from any job, is checked by the same engine: a violating write fails and nothing is committed. Generated columns remove repetitive derivation code (for example a `date` from a timestamp) and also let the engine use the derived column for partition pruning.

### 2. Core concepts and vocabulary
- **NOT NULL** — column must always have a value.
- **CHECK constraint** — boolean SQL expression every row must satisfy.
- **Generated column** — value computed from other columns by a declared expression.
- **Identity column** — auto-assigned increasing number (`GENERATED ALWAYS|BY DEFAULT AS IDENTITY`).
- **Default value** — expression used when a column is omitted on insert (needs a table feature).
- **Table feature** — constraints and generated columns are writer features recorded in the protocol.

### 3. How it works, step by step
1. Declare the rule in `CREATE TABLE` or `ALTER TABLE … ADD CONSTRAINT`.
2. For CHECK added later, Delta validates existing rows first and refuses if any violate.
3. On each write, Delta evaluates the constraint over incoming rows.
4. If any row fails, the whole transaction aborts with the constraint name and offending values.
5. For generated columns, omitted values are computed; supplied values must match the expression.

### 4. Worked example
```sql
CREATE TABLE orders (
  id        BIGINT GENERATED ALWAYS AS IDENTITY,
  ts        TIMESTAMP NOT NULL,
  order_dt  DATE GENERATED ALWAYS AS (CAST(ts AS DATE)),
  qty       INT,
  amount    DECIMAL(10,2)
) USING DELTA PARTITIONED BY (order_dt);

ALTER TABLE orders ADD CONSTRAINT qty_positive CHECK (qty > 0);

INSERT INTO orders (ts, qty, amount) VALUES (current_timestamp(), -1, 5.0);
-- DeltaInvariantViolationException: CHECK constraint qty_positive (qty > 0) violated
```
Filtering on `ts` can still prune `order_dt` partitions because Delta rewrites the predicate using the generation expression.

### 5. Under the hood
Constraints are stored as table properties (`delta.constraints.<name>`) and enforced by injecting a check into the write plan; NOT NULL lives in the schema. Identity values are allocated in ranges per writer, so they are unique and increasing but **not gap-free or strictly ordered across concurrent writes**. Adding these features bumps the writer protocol version, which can lock out older writers.

### 6. Performance and design implications
- Checks are evaluated per row on write; keep expressions simple.
- Partitioning on a generated column gives coarse pruning without users knowing the column exists.
- Identity columns do not block parallel appends, but values may have gaps and `GENERATED ALWAYS` identity columns cannot be written explicitly.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `ALTER TABLE … ADD CONSTRAINT n CHECK (…)` | Add rule | Enforce business invariant |
| `ALTER TABLE … DROP CONSTRAINT n` | Remove rule | Rule changed |
| `ALTER COLUMN … SET NOT NULL` | Require values | After cleaning data |
| `GENERATED ALWAYS AS (expr)` | Derived column | Date parts, hashes |
| `DESCRIBE DETAIL` | See protocol/features | After adding features |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| CHECK for invariants every producer must meet | Rule needs data from other rows/tables |
| Generated column for partition derivation | Expression is non-deterministic |
| Identity for surrogate keys | You need gap-free or dense keys |

### 9. Common mistakes
- Adding a CHECK on a dirty table → statement fails → fix or quarantine rows first.
- Assuming identity is gap-free → surprise gaps → treat as unique, not contiguous.
- Writing a value to a generated column that does not match → write fails → omit the column.

### 10. 🎯 Interview kit
**30-second answer:** Delta enforces NOT NULL and CHECK constraints on write and aborts the transaction on violation; generated and identity columns compute values automatically and are recorded as protocol features.
**Likely follow-ups:** *Are primary keys enforced?* → no, only informational in Unity Catalog. *Gaps in identity?* → yes.
**Signals interviewers look for:** the distinction between enforced and informational constraints.

### 11. Check yourself
- [ ] Add a CHECK constraint and show a failing insert.
- [ ] Define a generated date column and explain the pruning benefit.
- [ ] Explain why identity values may have gaps.
<!-- explainer:end -->

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Advanced Features › Generated Columns, Keys, and IDs
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Basic Operations on Delta Tables › Generated Columns
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Advanced Features › Comments
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Schema Handling › Print the schema\
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Schema Handling › Missing Data Column in Source DataFrame
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Mastering Relational Entities in Databricks › Schema declaration
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 5: Data Quality and Validation › Applying Data Validation Rules and Constraints
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — How to manipulate data on rows and columns › Creating columns
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Conclusion › D
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — E › G

