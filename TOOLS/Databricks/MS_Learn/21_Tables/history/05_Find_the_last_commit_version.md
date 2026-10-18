---
id: "TOOLS/Databricks/MS_Learn/21_Tables/history/05_Find_the_last_commit_version"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/history"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with table history - Find the last commit version

[← Restore a table to an earlier state](<04_Restore_a_table_to_an_earlier_stat.md>) · [overview ↑](<_index.md>) · section 5/5 of [Work with table history](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Audit every write to a Delta Lake or Apache Iceberg table with DESCRIBE HISTORY, query earlier versions with time travel, and restore a table to a past state.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/history](https://learn.microsoft.com/en-us/azure/databricks/tables/history); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To get the version number of the last commit written by the current `SparkSession` across all threads and all tables, query the SQL configuration `spark.databricks.<format>.lastCommitVersionInSession`. Replace `<format>` with either `delta` or `iceberg`, depending on your table's format.

For example:

### SQL

```sql
SET spark.databricks.delta.lastCommitVersionInSession
```

### Python

```python
spark.conf.get("spark.databricks.delta.lastCommitVersionInSession")
```

### Scala

```scala
spark.conf.get("spark.databricks.delta.lastCommitVersionInSession")
```

If no commits have been made by the `SparkSession`, querying the key returns an empty value.

Note

If you share the same `SparkSession` across multiple threads, it's similar to sharing a variable
across multiple threads. You might encounter race conditions for concurrent updates to the configuration value.
