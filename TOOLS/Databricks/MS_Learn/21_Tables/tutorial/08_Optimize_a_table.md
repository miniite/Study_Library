---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tutorial/08_Optimize_a_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create and manage Delta Lake tables - Optimize a table

[← Query an earlier version of the table using time travel](<07_Query_an_earlier_version_of_the_ta.md>) · [Clean up snapshots with the vacuum operation →](<09_Clean_up_snapshots_with_the_vacuum.md>) · section 8/9 of [Tutorial: Create and manage Delta Lake tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Create, upsert, read, write, update, delete, display history, query using time travel, optimize, liquid clustering, and clean up operations for Delta Lake tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial](https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Multiple changes to a table can create several small files, which slows read query performance. Use the optimize operation to improve speed by combining small files into larger ones. See [OPTIMIZE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-optimize).

### Python

```python
from delta.tables import *

deltaTable = DeltaTable.forName(spark, "workspace.default.people_10k")
deltaTable.optimize().executeCompaction()
```

### Scala

```scala
import io.delta.tables._

val deltaTable = DeltaTable.forName(spark, "workspace.default.people_10k")
deltaTable.optimize().executeCompaction()
```

### SQL

```sql
OPTIMIZE workspace.default.people_10k
```

Note

If predictive optimization is enabled, you do not need to optimize manually. Predictive optimization automatically manages maintenance tasks. For more information, see [Predictive optimization for Unity Catalog managed tables](<../predictive_optimization/_index.md>).

## Use liquid clustering

To further improve read performance, use liquid clustering to colocate related data. For example, enable clustering on the high cardinality column `firstName`. Use `OPTIMIZE FULL` to apply clustering to all existing data. For more information, see [Use liquid clustering for tables](<../clustering/_index.md>).

### Python

```python
spark.sql("ALTER TABLE workspace.default.people_10k CLUSTER BY (firstName)")
spark.sql("OPTIMIZE workspace.default.people_10k FULL")
```

### Scala

```scala
spark.sql("ALTER TABLE workspace.default.people_10k CLUSTER BY (firstName)")
spark.sql("OPTIMIZE workspace.default.people_10k FULL")
```

### SQL

```sql
ALTER TABLE workspace.default.people_10k CLUSTER BY (firstName);
OPTIMIZE workspace.default.people_10k FULL;
```
