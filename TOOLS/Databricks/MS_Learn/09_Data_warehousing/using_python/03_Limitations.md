---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/using_python/03_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/using-python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Python with standalone pipelines - Limitations

[← Submit SQL statements with `spark.sql()`](<02_Submit_SQL_statements_with_spark_s.md>) · [overview ↑](<_index.md>) · section 3/3 of [Use Python with standalone pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Create and refresh standalone materialized views and streaming tables from a Python notebook, either with the pipelines decorators or with SQL statements.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/using-python](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/using-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Standalone materialized views and streaming tables created on serverless general compute have additional limitations, such as no support for asynchronous refreshes and no per-table cost attribution. For the full list, see [Serverless general compute](<../compute.md#serverless-general-compute>).

Because these pipelines run on serverless general compute rather than a SQL warehouse, they do not inherit custom tags from an enclosing warehouse. Warehouse tag propagation to `system.billing.usage` applies only to materialized views and streaming tables whose statements run from a SQL warehouse. See [Attribute costs to the SQL warehouse with custom tags](<../materialized_monitor/_index.md>).

Tables defined with the pipelines decorators have the following additional limitations:

- You can't refresh them with a `REFRESH` statement or schedule refreshes with `SCHEDULE` or `TRIGGER ON UPDATE`. See [Refresh a table](#refresh-a-table).
- Expectations, additional flows, change data capture (CDC) flows, sinks, and temporary views are not supported. See [Unsupported APIs](#unsupported-apis).
- `private=True` is not supported.

## Additional resources

- [Requirements for standalone pipelines](<../compute.md>)
- [Use standalone materialized views](<../materialized/_index.md>)
- [Use standalone streaming tables](<../streaming/_index.md>)
- [Schedule refreshes](<../schedule_refreshes/_index.md>)
- [Full refresh for streaming tables](<../../07_Data_Engineering/full_refresh_st.md>)
- [Lakeflow pipelines Python language reference](<../../07_Data_Engineering/python_ref.md>)
