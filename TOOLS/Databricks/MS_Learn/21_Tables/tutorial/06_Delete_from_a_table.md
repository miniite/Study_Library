---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tutorial/06_Delete_from_a_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create and manage Delta Lake tables - Delete from a table

[← Update a table](<05_Update_a_table.md>) · [Query an earlier version of the table using time travel →](<07_Query_an_earlier_version_of_the_ta.md>) · section 6/9 of [Tutorial: Create and manage Delta Lake tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Create, upsert, read, write, update, delete, display history, query using time travel, optimize, liquid clustering, and clean up operations for Delta Lake tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial](https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Remove data that matches a predicate from a Delta Lake table. For example, the code below demonstrates two delete operations: first deleting rows where age is less than 18, then deleting rows where age is less than 21.

### Python

```python
from delta.tables import *
from pyspark.sql.functions import *

deltaTable = DeltaTable.forName(spark, "workspace.default.people_10k")

# Declare the predicate and delete rows using a SQL-formatted string.
deltaTable.delete("age < '18'")

# Declare the predicate and delete rows using Spark SQL functions.
deltaTable.delete(col('age') < '21')

# View the updated table.
df = spark.read.table("workspace.default.people_10k")
display(df)
```

### Scala

```scala
import io.delta.tables._
import org.apache.spark.sql.functions._

val deltaTable = DeltaTable.forName(spark, "workspace.default.people_10k")

// Declare the predicate and delete rows using a SQL-formatted string.
deltaTable.delete("age < '18'")

// Declare the predicate and delete rows using Spark SQL functions.
deltaTable.delete(col("age") < "21")

// View the updated table.
val df = spark.read.table("workspace.default.people_10k")
display(df)
```

### SQL

```sql
-- Delete rows using a predicate.
DELETE FROM workspace.default.people_10k WHERE age < '21';

-- View the updated table.
SELECT * FROM workspace.default.people_10k;
```

Important

Deletion removes the data from the latest version of the Delta Lake table but does not remove it from physical storage until the old versions are explicitly vacuumed. For more information, see [vacuum](<../vacuum/_index.md>).

## Display table history

Use the `DeltaTable.history` method in [Python](https://docs.delta.io/latest/api/python/spark/index.html) and [Scala](https://docs.delta.io/latest/api/scala/spark/io/delta/tables/DeltaTable.html) and the [DESCRIBE HISTORY](<../history/_index.md>) statement in SQL to view the provenance information for each write to a table.

### Python

```python
from delta.tables import *

deltaTable = DeltaTable.forName(spark, "workspace.default.people_10k")
display(deltaTable.history())
```

### Scala

```scala
import io.delta.tables._

val deltaTable = DeltaTable.forName(spark, "workspace.default.people_10k")
display(deltaTable.history())
```

### SQL

```sql
DESCRIBE HISTORY workspace.default.people_10k
```
