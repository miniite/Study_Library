---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tutorial/07_Query_an_earlier_version_of_the_ta"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create and manage Delta Lake tables - Query an earlier version of the table using time travel

[← Delete from a table](<06_Delete_from_a_table.md>) · [Optimize a table →](<08_Optimize_a_table.md>) · section 7/9 of [Tutorial: Create and manage Delta Lake tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Create, upsert, read, write, update, delete, display history, query using time travel, optimize, liquid clustering, and clean up operations for Delta Lake tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial](https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Query an older snapshot of a Delta Lake table using Delta Lake time travel. To query a specific version, use the table's version number or timestamp. For example, query version `0` or timestamp `2026-01-05T23:09:47.000+00:00` from the table's history.

### Python

```python
from delta.tables import *

deltaTable = DeltaTable.forName(spark, "workspace.default.people_10k")
deltaHistory = deltaTable.history()

# Query using the version number.
display(deltaHistory.where("version == 0"))

# Query using the timestamp.
display(deltaHistory.where("timestamp == '2026-01-05T23:09:47.000+00:00'"))
```

### Scala

```scala
import io.delta.tables._

val deltaTable = DeltaTable.forName(spark, "workspace.default.people_10k")
val deltaHistory = deltaTable.history()

// Query using the version number.
display(deltaHistory.where("version == 0"))

// Query using the timestamp.
display(deltaHistory.where("timestamp == '2026-01-05T23:09:47.000+00:00'"))
```

### SQL

```sql
-- Query using the version number
SELECT * FROM workspace.default.people_10k VERSION AS OF 0;

-- Query using the timestamp
SELECT * FROM workspace.default.people_10k TIMESTAMP AS OF '2026-01-05T23:09:47.000+00:00';
```

For timestamps, only date or timestamp strings are accepted. For example, strings must be formatted as `"2026-01-05T22:43:15.000+00:00"` or `"2026-01-05 22:43:15"`.

Use `DataFrameReader` options to create a DataFrame from a Delta Lake table that is fixed to a specific version or timestamp of the table.

### Python

```python
# Query using the version number.
df = spark.read.option('versionAsOf', 0).table("workspace.default.people_10k")

# Query using the timestamp.
df = spark.read.option('timestampAsOf', '2026-01-05T23:09:47.000+00:00').table("workspace.default.people_10k")

display(df)
```

### Scala

```scala
// Query using the version number.
val dfVersion = spark.read
  .option("versionAsOf", 0)
  .table("workspace.default.people_10k")

// Query using the timestamp.
val dfTimestamp = spark.read
  .option("timestampAsOf", "2026-01-05T23:09:47.000+00:00")
  .table("workspace.default.people_10k")

display(dfVersion)
display(dfTimestamp)
```

### SQL

```sql
-- Create a temporary view from version 0 of the table.
CREATE OR REPLACE TEMPORARY VIEW people_10k_v0 AS
SELECT * FROM workspace.default.people_10k VERSION AS OF 0;

-- Create a temporary view from a previous timestamp of the table.
CREATE OR REPLACE TEMPORARY VIEW people_10k_t0 AS
SELECT * FROM workspace.default.people_10k TIMESTAMP AS OF '2026-01-05T23:09:47.000+00:00';

SELECT * FROM people_10k_v0;
SELECT * FROM people_10k_t0;
```

For more information, see [Work with table history](<../history/_index.md>).
