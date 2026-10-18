---
id: "TOOLS/Databricks/MS_Learn/25_Administration/lineage/06_Retrieve_lineage_records_based_on"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lineage system tables reference - Retrieve lineage records based on external table name

[← Troubleshooting external table queries](<05_Troubleshooting_external_table_que.md>) · [overview ↑](<_index.md>) · section 6/6 of [Lineage system tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how view and analyze the table lineage and column lineage system tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you don't want to manually retrieve the cloud storage path to find lineage, you can use the following function to get lineage data using the table name. You can also replace `system.access.table_lineage` with `system.access.column_lineage` in the function if you want to query column lineage.

```python
def getLineageForTable(table_name):
  table_path = spark.sql(f"describe detail {table_name}").select("location").head()[0]

  df = spark.read.table("system.access.table_lineage")
  return df.where(
    (df.source_table_full_name == table_name)
    | (df.target_table_full_name == table_name)
    | (df.source_path == table_path)
    | (df.target_path == table_path)
  )
```

Then use the following command to call the function and display lineage records for the external table:

```python
display(getLineageForTable("table_name"))
```
