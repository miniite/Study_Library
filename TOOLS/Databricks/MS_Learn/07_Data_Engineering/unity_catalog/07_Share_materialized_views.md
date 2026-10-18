---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/unity_catalog/07_Share_materialized_views"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Unity Catalog with pipelines - Share materialized views

[← Ingest data into a Unity Catalog pipeline](<06_Ingest_data_into_a_Unity_Catalog_p.md>) · [Add, change, or delete data in a streaming table →](<08_Add_change_or_delete_data_in_a_str.md>) · section 7/9 of [Use Unity Catalog with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Configure Lakeflow pipelines with Unity Catalog: requirements, Unity Catalog and Hive metastore sources, permissions, lineage, and row filters and column masks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, only the pipeline owner has permission to query datasets created by the pipeline. You can give other users the ability to query a table by using [GRANT](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-grant) statements and you can revoke query access using [REVOKE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-revoke) statements. For more information about privileges in Unity Catalog, see [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

### Grant select on a table

```sql
GRANT SELECT ON TABLE
  my_catalog.my_schema.table_name
TO
  `user@databricks.com`
```

### Revoke select on a table

```sql
REVOKE SELECT ON TABLE
  my_catalog.my_schema.table_name
FROM
  `user@databricks.com`
```

## Grant create table or create materialized view privileges

```sql
GRANT CREATE { MATERIALIZED VIEW | TABLE } ON SCHEMA
  my_catalog.my_schema
TO
  { principal | user }
```

## View lineage for a pipeline

Lineage for tables defined in pipelines is visible in Catalog Explorer. The Catalog Explorer lineage UI shows the upstream and downstream tables for materialized views or streaming tables in a Unity Catalog-enabled pipeline. To learn more about Unity Catalog lineage, see [Lineage in Unity Catalog](<../../27_Unity_Catalog/data_lineage/_index.md>).

For a materialized view or streaming table in a Unity Catalog-enabled pipeline, the Catalog Explorer lineage UI also links to the pipeline that produced the materialized view or streaming table if the pipeline is accessible from the current workspace.
