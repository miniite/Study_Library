---
id: "TOOLS/Delta_Lake/03_Maintenance_and_Performance/Table_Properties_and_Configuration"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Table Properties and Configuration

**L4 Advanced** · [↑ Maintaining and Tuning Delta Tables](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Delta table properties (`delta.*` keys stored in the table's metadata) switch behaviours such as retention, change data feed, auto-optimisation and file statistics on a per-table basis, while Spark configs set session or cluster defaults.

### 1. The big picture
Delta behaviour is controlled at two levels. **Table properties** live in the transaction log's metadata, travel with the table, and apply to every reader and writer. **Spark configuration** applies to a session or cluster and is useful for defaults or temporary overrides. Knowing which level a setting belongs to — and how to view, change and remove it — is basic day-to-day Delta administration.

### 2. Core concepts and vocabulary
- **Table property** — key/value pair stored in the table's metadata via `TBLPROPERTIES`.
- **`delta.*` keys** — properties Delta itself interprets (others are just labels).
- **Default table property** — Spark conf of the form `spark.databricks.delta.properties.defaults.<name>` applied to *newly created* tables.
- **Protocol/feature property** — properties that enable table features and may bump reader/writer protocol versions.
- **Change Data Feed (CDF)** — row-level change tracking enabled by `delta.enableChangeDataFeed`.

### 3. How it works, step by step
1. Properties can be set at creation: `CREATE TABLE … TBLPROPERTIES (…)`.
2. Or changed later with `ALTER TABLE … SET TBLPROPERTIES`; this is a metadata commit appearing in `DESCRIBE HISTORY`.
3. View them with `SHOW TBLPROPERTIES t` (all) or `SHOW TBLPROPERTIES t ('key')` (one).
4. Remove with `ALTER TABLE … UNSET TBLPROPERTIES ('key')` (use `IF EXISTS` to avoid errors).
5. Set defaults for future tables with the Spark conf prefix; existing tables are not affected.
6. Features that change on-disk behaviour apply to *new* commits; they are not applied retroactively (e.g. CDF records changes only after it is enabled).

Common properties:

| Property | Effect |
|---|---|
| `delta.logRetentionDuration` | how long log history is kept (default 30 days) |
| `delta.deletedFileRetentionDuration` | min age before VACUUM deletes stale files (default 7 days) |
| `delta.enableChangeDataFeed` | record row-level changes |
| `delta.autoOptimize.optimizeWrite` / `autoCompact` | fewer small files (Databricks) |
| `delta.dataSkippingNumIndexedCols` | number of leading columns with statistics (default 32) |
| `delta.appendOnly` | forbid updates/deletes |
| `delta.checkpointInterval` | commits between checkpoints |
| `delta.columnMapping.mode` | allow rename/drop columns safely |

### 4. Worked example
```sql
CREATE TABLE sales.orders (id BIGINT, customer STRING, amount DOUBLE, ts TIMESTAMP)
TBLPROPERTIES (delta.enableChangeDataFeed = true,
               delta.logRetentionDuration = 'interval 90 days');

SHOW TBLPROPERTIES sales.orders;

ALTER TABLE sales.orders SET TBLPROPERTIES (
  delta.deletedFileRetentionDuration = 'interval 90 days',
  delta.autoOptimize.optimizeWrite  = true);

ALTER TABLE sales.orders UNSET TBLPROPERTIES IF EXISTS ('delta.autoOptimize.optimizeWrite');
```
```python
# defaults for tables created later in this session
spark.conf.set("spark.databricks.delta.properties.defaults.enableChangeDataFeed", "true")
```
Reading the result: `SHOW TBLPROPERTIES` lists keys including `delta.minReaderVersion`/`minWriterVersion`; the CDF property shows `true`. Changes made via `ALTER` appear as `SET TBLPROPERTIES` entries in history. A table created after the Spark default is set shows the property automatically; the earlier `sales.orders` does not unless you alter it.

### 5. Under the hood
Properties are stored in the `metaData` action's `configuration` map in the log JSON/checkpoint. Because they are part of table metadata, every engine reading the table sees them — contrast with session configs, which affect only the current cluster. Some properties are *protocol-relevant*: enabling column mapping, deletion vectors or similar features raises the minimum reader/writer protocol, after which older clients cannot read the table. The upgrade is typically one-way, so test before enabling in production.

### 6. Performance and design implications
- `dataSkippingNumIndexedCols`: stats on wide tables beyond the indexed columns give no skipping — reorder columns or raise the number for filter columns.
- Auto-optimise reduces small files at the cost of slightly slower writes.
- CDF increases storage a little (change files) but removes the need for diff queries downstream.
- Long retention increases storage and listing time; set deliberately.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `SHOW TBLPROPERTIES t` | list properties | audit a table |
| `ALTER TABLE … SET TBLPROPERTIES` | add/modify | enable features, retention |
| `ALTER TABLE … UNSET TBLPROPERTIES` | remove | roll back a setting |
| `spark.databricks.delta.properties.defaults.*` | defaults for new tables | team/platform standards |
| `DESCRIBE DETAIL t` | includes `properties` column | quick view |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Table property — behaviour must travel with the table for all readers/writers | Setting is a temporary experiment (use session conf) |
| Spark default — enforce standards for new tables | You expect it to change existing tables (it won't) |
| Enable CDF early on tables that feed downstream pipelines | Table is high-churn and downstream never needs row-level changes |

### 9. Common mistakes
- Enabling CDF and expecting past changes → only post-enable changes are recorded → enable at creation.
- Setting only one of the two retention properties → partial time travel → set both.
- Enabling a protocol-upgrading feature on a shared table → older readers break → check consumer versions first.
- Typos in `delta.*` keys → silently stored as plain labels → verify with `SHOW TBLPROPERTIES`.
- Assuming Spark defaults update existing tables → they don't.

### 10. 🎯 Interview kit
**30-second answer:** Table properties are `TBLPROPERTIES` stored in the Delta log metadata; they control retention, CDF, stats, auto-optimise and more, and apply to every client. Spark configs are session/cluster scope. You set with `ALTER … SET`, view with `SHOW TBLPROPERTIES`, remove with `UNSET`.

**Structure a longer answer:** clarify scope (table vs session) → mechanism (metaData configuration, protocol versions) → trade-offs → scenario (enable CDF + 90-day retention for an audited table).

**Likely follow-ups:**
- *Does a property change rewrite data?* → No, metadata commit only.
- *How do you set platform-wide defaults?* → Spark defaults prefix, new tables only.
- *Risk of enabling features?* → protocol upgrade.

**Signals interviewers look for:** distinguishing scope, awareness of protocol upgrades and non-retroactive behaviour.

### 11. Check yourself
- [ ] Enable CDF at creation and explain why not later-only.
- [ ] Show, change and unset a property.
- [ ] Explain where properties are stored and why all engines see them.
- [ ] Name the two retention properties and their defaults.
<!-- explainer:end -->

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Maintaining Your Delta Lake › (Spark Only) Default Table Properties
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Using Time Travel › Enabling the CDF
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Maintaining Your Delta Lake › Using Delta Lake Table Properties
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Maintaining Your Delta Lake › Populate the Table
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Basic Operations on Delta Tables › In this Create Table, you do NOT specify a location, so you are\
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Maintaining Your Delta Lake › Remove Table Properties
- *Databricks Lakehouse Platform Cookbook* — Alan L. Dennis — CHAPTER 6Extracting from Source and Loading to Bronze(#contents.xhtml_ch06a) (cont.)
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — T
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Diving into the Delta Lake Ecosystem › Viewing table properties
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Advanced Features › Python

