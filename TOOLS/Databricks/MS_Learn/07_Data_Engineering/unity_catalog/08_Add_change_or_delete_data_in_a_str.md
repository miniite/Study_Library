---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/unity_catalog/08_Add_change_or_delete_data_in_a_str"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Unity Catalog with pipelines - Add, change, or delete data in a streaming table

[← Share materialized views](<07_Share_materialized_views.md>) · [Publish tables with row filters and column masks →](<09_Publish_tables_with_row_filters_an.md>) · section 8/9 of [Use Unity Catalog with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Configure Lakeflow pipelines with Unity Catalog: requirements, Unity Catalog and Hive metastore sources, permissions, lineage, and row filters and column masks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use [data manipulation language](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/#dml-statements) (DML) statements, including insert, update, delete, and merge statements, to modify streaming tables published to Unity Catalog. Support for DML queries against streaming tables enables use cases such as updating tables for compliance with the General Data Protection Regulation (GDPR).

Note

- DML statements that modify the table schema of a streaming table are not supported. Ensure that your DML statements do not attempt to evolve the table schema.
- DML statements that update a streaming table can be run only in a shared Unity Catalog cluster or a SQL warehouse using Databricks Runtime 13.3 LTS and above.
- Because streaming requires append-only data sources, if your processing requires streaming from a source streaming table with changes (for example, by DML statements), set the [skipChangeCommits flag](<../load/_index.md>) when reading the source streaming table. When `skipChangeCommits` is set, transactions that delete or modify records on the source table are ignored. If your processing does not require a streaming table, you can use a materialized view (which does not have the append-only restriction) as the target table.

The following are examples of DML statements to modify records in a streaming table.

### Delete records with a specific ID:

```sql
DELETE FROM my_streaming_table WHERE id = 123;
```

### Update records with a specific ID:

```sql
UPDATE my_streaming_table SET name = 'Jane Doe' WHERE id = 123;
```
