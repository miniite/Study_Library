---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/using_alter_sql"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/using-alter-sql"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use ALTER statements with pipeline datasets

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/using-alter-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - Use `ALTER` statements to change dataset properties in Lakeflow pipelines, Databricks SQL, or Lakeflow Connect without conflicting with pipeline definitions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/using-alter-sql](https://learn.microsoft.com/en-us/azure/databricks/ldp/using-alter-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakeflow pipelines are defined in dedicated source code that you author in either SQL or Python, for example, in the [Lakeflow Pipelines Editor](<multi_file_editor/_index.md>).

Lakeflow Connect creates pipelines that ingest data, and create ingestion streaming tables.

Azure Databricks also provides a SQL environment called [Databricks SQL](<../09_Data_warehousing/concepts.md>). You can create materialized views and streaming tables with Databricks SQL using pipeline functionality outside of Lakeflow (see [Standalone materialized views and streaming tables](<../09_Data_warehousing/mv_st.md>)). Typically, Databricks SQL is not used to create update Lakeflow pipelines.

However you can use `ALTER` SQL statements in Databricks SQL to modify the properties of a dataset created with either Lakeflow pipelines, Databricks SQL, or Lakeflow Connect. Use these SQL statements from any Databricks SQL environment, whether you are modifying Lakeflow pipeline datasets, standalone pipeline datasets, or Lakeflow Connect datasets.

- Streaming tables - [ALTER STREAMING TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-streaming-table)
- Materialized views - [ALTER MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-materialized-view)

For datasets backed by a standalone pipeline created in Databricks SQL, you can also change the owner with `SET OWNER TO`.

`SET OWNER TO` cannot set a group as the owner. To make a group the owner of a materialized view or streaming table, use the workspace UI. See [Set the run-as identity to a group](<configure_pipeline/_index.md>).

Note

You can't modify the schedule or trigger of a dataset defined in Lakeflow pipelines with an `ALTER` statement.

## Limitation: Pipeline updates and changes made with `ALTER`

There are cases where `ALTER` statements conflict with the definition of the pipeline-created datasets. The SQL that defines a table or view in a pipeline is re-run on each update. This can undo changes you make with an `ALTER` statement.

For example, if you have a SQL statement that defines a materialized view, like the following:

```sql
CREATE OR REPLACE MATERIALIZED VIEW masked_view (
    id int,
    name string,
    region string,
    ssn string MASK catalog.schema.ssn_mask_fn
  )
  WITH ROW FILTER catalog.schema.us_filter_fn ON (region)
  AS SELECT id, name, region, ssn
       FROM employees;
```

Then you try to remove the mask from the `ssn` column using an `ALTER` statement, like this:

```sql
ALTER MATERIALIZED VIEW masked_view ALTER COLUMN ssn DROP MASK;
```

The mask is removed, but the next time the materialized view is updated the SQL definition adds it back.

To safely remove the mask, you must edit the SQL definition to remove the mask and then run the `ALTER` command to `DROP` the mask.

Note

To edit a Lakeflow pipeline, edit its source in the [pipeline editor](<multi_file_editor/10_Pipeline_configuration.md#pipeline-configuration>). To edit the definition of a standalone pipeline, run the modified SQL statement in any Databricks SQL environment.

## Additional resources

- [Standalone materialized views and streaming tables](<../09_Data_warehousing/mv_st.md>)
- [Develop Lakeflow pipelines](<pipelines.md>)
- [Develop Lakeflow pipelines code with SQL](<sql_dev/_index.md>)
