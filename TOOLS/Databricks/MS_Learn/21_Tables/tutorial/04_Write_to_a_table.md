---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tutorial/04_Write_to_a_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create and manage Delta Lake tables - Write to a table

[← Upsert to a table](<03_Upsert_to_a_table.md>) · [Update a table →](<05_Update_a_table.md>) · section 4/9 of [Tutorial: Create and manage Delta Lake tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Create, upsert, read, write, update, delete, display history, query using time travel, optimize, liquid clustering, and clean up operations for Delta Lake tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial](https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Delta Lake uses the standard syntax for writing data to tables. To add new data to an existing Delta Lake table, use the append mode. Unlike upserting, writing to a table does not check for duplicate records.

### Python

```python
from pyspark.sql.types import StructType, StructField, StringType, IntegerType
from pyspark.sql.functions import col

schema = StructType([
  StructField("id", IntegerType(), True),
  StructField("firstName", StringType(), True),
  StructField("lastName", StringType(), True),
  StructField("gender", StringType(), True),
  StructField("age", IntegerType(), True)
])

data = [
  (10007, 'Miku', 'Hatsune', 'F', 25)
]

# Create the new data.
df  = spark.createDataFrame(data, schema)

# Append the new data to the target table.
df.write.mode("append").saveAsTable("workspace.default.people_10k")

# View the new addition.
df = spark.read.table("workspace.default.people_10k")
df_filtered = df.filter(df["id"] == 10007)
display(df_filtered)
```

### Scala

```scala
// Create the new data.
val data = Seq(
  (10007, "Miku", "Hatsune", "F", 25)
)

val df = spark.createDataFrame(data)
  .toDF("id", "firstName", "lastName", "gender", "age")

// Append the new data to the target table
df.write.mode("append").saveAsTable("workspace.default.people_10k")

// View the new addition.
val df2 = spark.read.table("workspace.default.people_10k")
val df_filtered = df2.filter($"id" === 10007)
display(df_filtered)
```

### SQL

```sql
CREATE OR REPLACE TABLE workspace.default.people_10k_new (
  id INT,
  firstName STRING,
  lastName STRING,
  gender STRING,
  age INT
);

-- Insert the new data.
INSERT INTO workspace.default.people_10k_new VALUES
  (10007, 'Miku', 'Hatsune', 'F', 25);

-- Append the new data to the target table.
INSERT INTO workspace.default.people_10k
SELECT * FROM workspace.default.people_10k_new;

-- View the new addition.
SELECT * FROM workspace.default.people_10k WHERE id = 10007;
```

Databricks notebook cell outputs display a maximum of 10,000 rows or 2 MB, whichever is lower. Because `workspace.default.people_10k` contains more than 10,000 rows, only the first 10,000 rows appear in the notebook output for `display(df)`. The additional rows are present in the table, but are not rendered in the notebook output due to this limit. You can view the additional rows by specifically filtering for them.

To replace all the data in a table, use the overwrite mode.

### Python

```python
df.write.mode("overwrite").saveAsTable("workspace.default.people_10k")
```

### Scala

```scala
df.write.mode("overwrite").saveAsTable("workspace.default.people_10k")
```

### SQL

```sql
INSERT OVERWRITE TABLE workspace.default.people_10k SELECT * FROM workspace.default.people_10k_2
```
