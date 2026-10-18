---
id: "TOOLS/Databricks/MS_Learn/21_Tables/update_schema/03_Replace_table_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/update-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update table schemas with schema evolution - Replace table schema

[← Enable schema evolution](<02_Enable_schema_evolution.md>) · [overview ↑](<_index.md>) · section 3/3 of [Update table schemas with schema evolution](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Azure Databricks supports explicit DDL and automatic schema evolution to add, rename, reorder, drop, or change columns in Delta Lake and Apache Iceberg tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/update-schema](https://learn.microsoft.com/en-us/azure/databricks/tables/update-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, overwriting the data in a table doesn't overwrite the schema. When overwriting a table using `mode("overwrite")` without `replaceWhere`, you might still want to overwrite the schema of the data being written.

To replace the schema and partitioning of the table, set the `overwriteSchema` option to `true`:

```python
df.write.option("overwriteSchema", "true")
```

Note

You cannot specify `overwriteSchema` as `true` when using dynamic partition overwrite. See [Dynamic partition overwrites with `partitionOverwriteMode` (legacy)](<../../07_Data_Engineering/selective_overwrite/_index.md>).
