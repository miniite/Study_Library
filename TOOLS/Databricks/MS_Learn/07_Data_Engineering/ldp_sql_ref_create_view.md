---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_sql_ref_create_view"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-view"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE VIEW (pipelines)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-view)

<!-- explainer:start -->
> **From Microsoft Learn** - Create a view in Lakeflow pipelines SQL with the `CREATE VIEW` statement: a virtual table with no physical data, based on a SQL query.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-view](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-view); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Constructs a virtual table with no physical data based on the result-set of a SQL query in a pipeline.

## Syntax

The following describes the syntax for declaring views with SQL:

```
CREATE VIEW view_name
  [ COMMENT view_comment ]
  [ TBLPROPERTIES ]
  AS query
```

## Parameters

- **view\_name**

  The name for the view. The name must be unique within the catalog and schema targeted by the pipeline.
- **view\_comment**

  An optional description for the view.
- **TBLPROPERTIES**

  An optional list of [table properties](<properties/_index.md>) for the table.
- **query**

  A query that constructs the view from base tables or other views.

## Required permissions

The run-as user for the pipeline must have the following permissions to be able to create a view:

- SELECT privilege on the base tables referenced by the view.
- USE CATALOG privilege on the parent catalog and the USE SCHEMA privilege on the parent schema.
- CREATE TABLE privilege on the schema for the view.

For a user to be able to update the view within the pipeline, they must have the following permissions:

- USE CATALOG privilege on the parent catalog and the USE SCHEMA privilege on the parent schema.
- MANAGE permission for the view.
- SELECT privileges on the base tables referenced by the view.

For a user to be able to query the resulting view, they must have the following permissions:

- USE CATALOG privilege on the parent catalog and the USE SCHEMA privilege on the parent schema.
- SELECT privilege on the view.

## Limitations

- `CREATE VIEW` is only available in pipelines that support the default publishing mode. Pipelines that use the LIVE schema (legacy) are not supported. For more information, see [LIVE schema (legacy)](<live_schema.md>).
- The pipeline must be a Unity Catalog pipeline.
- Expectations, in the form of `CONSTRAINT` clauses, are not supported.
- Views cannot have streaming queries, or be used as a streaming source.
- Per-column `COMMENT` clauses are not applied to views created in a pipeline. The published column instead inherits the comment of the underlying source column.

## Examples

```sql
-- Create a view from an external data source
CREATE VIEW taxi_raw AS SELECT *
  FROM read_files("/databricks-datasets/nyctaxi/sample/json/");

-- Use a view to create a filtered view:
CREATE VIEW taxi_silver AS SELECT *
  FROM taxi_raw
  WHERE distance > 0.0;
```
