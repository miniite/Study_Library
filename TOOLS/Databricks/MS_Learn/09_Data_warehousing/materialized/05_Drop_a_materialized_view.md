---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/materialized/05_Drop_a_materialized_view"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use standalone materialized views - Drop a materialized view

[← Permanently delete records from a materialized view with deletion vectors enabled](<04_Permanently_delete_records_from_a.md>) · [Understand the costs of a materialized view →](<06_Understand_the_costs_of_a_material.md>) · section 5/7 of [Use standalone materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Create, refresh, and query standalone materialized views with `CREATE MATERIALIZED VIEW` to precompute results and speed up analytical queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

To submit the command to drop a materialized view, you must be the owner of that materialized view or have the `MANAGE` privilege on the materialized view.

To drop a materialized view, use the [DROP VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-drop-view) statement. To submit a `DROP` statement, you can use the SQL editor in the Azure Databricks UI, the [Databricks SQL CLI](<../../23_Developers/databricks_sql_cli/_index.md>), or the [Databricks SQL API](<../../23_Developers/sql_execution_tutorial/_index.md>). The following example drops the `mv1` materialized view:

```sql
DROP MATERIALIZED VIEW mv1;
```

You can also use the Catalog Explorer to drop a materialized view.

1. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar.
2. In the Catalog Explorer tree at the left, open the catalog and select the schema where your materialized view is located.
3. Open the **Tables** item under the schema you selected, and click the materialized view.
4. On the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>), select **Delete**.
