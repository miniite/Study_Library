---
id: "TOOLS/Databricks/MS_Learn/25_Administration/lineage/05_Troubleshooting_external_table_que"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lineage system tables reference - Troubleshooting external table queries

[← Lineage system table example](<04_Lineage_system_table_example.md>) · [Retrieve lineage records based on external table name →](<06_Retrieve_lineage_records_based_on.md>) · section 5/6 of [Lineage system tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how view and analyze the table lineage and column lineage system tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you reference an external table using its cloud storage path, the associated lineage record only includes the path name and not the table name. As an example, the lineage record for this query would include the path name and not the table name:

```sql
SELECT * FROM delta.`abfss://my-container-name@storage-account-name.dfs.core.windows.net/table1`;
```

If you are trying to query lineage records for an external table referenced by path, you must filter the query using `source_path` or `target_path` instead of `source_table_full_name` or `target_table_full_name`. For example, the following query pulls all lineage records for an external table:

```sql
SELECT *
FROM system.access.table_lineage
WHERE
  source_path = "abfss://my-container-name@storage-account-name.dfs.core.windows.net/table1" OR
  target_path = "abfss://my-container-name@storage-account-name.dfs.core.windows.net/table1";
```
