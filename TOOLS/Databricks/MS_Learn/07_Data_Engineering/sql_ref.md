---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/sql_ref"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-ref"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline SQL language reference

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-ref)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference for the Lakeflow pipelines SQL interface: AUTO CDC INTO, CREATE FLOW, and CREATE statements for materialized views, streaming tables, and views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-ref](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-ref); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Lakeflow pipelines SQL programming interface defines pipelines with `CREATE` statements, `CREATE FLOW`, and `AUTO CDC INTO`.

- For conceptual information and an overview of using Lakeflow pipelines SQL, see [Develop Lakeflow pipelines code with SQL](<sql_dev/_index.md>).
- For information on the Python API, see the [Lakeflow pipelines Python language reference](<python_ref.md>).
- For more information about SQL in Databricks, see [SQL language reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/).

You can use Python user-defined functions (UDFs) in your SQL queries, but you must define these UDFs in Python files before calling them in SQL source files. See [Python scalar user-defined functions (UDFs)](<../23_Developers/python_e51cb7/_index.md>).

## SQL statements

Use these statements to work with pipelines in SQL.

- [AUTO CDC INTO](<ldp_sql_ref_apply_changes_into/_index.md>)
- [CREATE FLOW](<ldp_sql_ref_create_flow/_index.md>)
- [CREATE MATERIALIZED VIEW](<ldp_sql_ref_create_materialized_view/_index.md>)
- [CREATE STREAMING TABLE](<ldp_sql_ref_create_streaming_table/_index.md>)
- [CREATE TABLE ... FLOW](<ldp_sql_ref_create_table_flow.md>)
- [CREATE TEMPORARY VIEW](<ldp_sql_ref_create_temporary_view.md>)
- [CREATE VIEW](<ldp_sql_ref_create_view.md>)

You can also use the following statements to work with pipelines, but they must be run from Databricks SQL, not from within a pipeline. See [Get started with data warehousing using Databricks SQL](<../09_Data_warehousing/get_started.md>), and [Use `ALTER` statements with pipeline datasets](<using_alter_sql.md>).

- [ALTER STREAMING TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-streaming-table)
- [ALTER MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-materialized-view)
- [EXPLAIN CREATE MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-explain-materialized-view)
