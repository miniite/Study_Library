---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_sql_ref_create_materialized_view/01_Syntax_Parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-materialized-view"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE MATERIALIZED VIEW (pipelines) - Syntax + Parameters

[← overview](<_index.md>) · [Required permissions →](<02_Required_permissions.md>) · section 1/4 of [CREATE MATERIALIZED VIEW (pipelines)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Create a materialized view in a pipeline with the `CREATE MATERIALIZED VIEW` SQL statement. Each pipeline update recalculates its results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-materialized-view](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-materialized-view); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Syntax

```
CREATE [OR REFRESH] [PRIVATE] MATERIALIZED VIEW
  view_name
  [ column_list ]
  [ view_clauses ]
  AS query

column_list
   ( { column_name column_type column_properties } [, ...]
    [ CONSTRAINT expectation_name EXPECT (expectation_expr)
      [ ON VIOLATION { FAIL UPDATE | DROP ROW } ] ] [, ...]
    [ , table_constraint ] [...] )

   column_properties
      { NOT NULL | COMMENT column_comment | column_constraint | MASK clause } [ ... ]

view_clauses
  { USING { DELTA | ICEBERG } |
    PARTITIONED BY (col [, ...]) |
    CLUSTER BY clause |
    LOCATION path |
    COMMENT view_comment |
    TBLPROPERTIES clause |
    REFRESH POLICY refresh_clause |
    WITH { ROW FILTER clause } } [...]
```

- **REFRESH**

  If specified, creates the view, or updates an existing view and its content.
- **PRIVATE**

  Creates a private materialized view. A private materialized view can be useful as an intermediate table within a pipeline that you do not want published to the catalog.

  - They are not added to the catalog and are only accessible within the defining pipeline
  - They can have the same name as an existing object in the catalog. Within the pipeline, if a private materialized view and an object in the catalog have the same name, references to the name resolve to the private materialized view.
  - Private materialized views are only persisted across the lifetime of the pipeline, not just a single update.

  Private materialized views were previously created with the `TEMPORARY` parameter.
- **view\_name**

  The name of the newly created view. The fully qualified view name must be unique.

  Private materialized views can have the same name as an object that is published in the catalog.
- **column\_list**

  Optionally labels the columns in the query result of the view.
  If you provide a column list the number of column aliases must match the number of expressions in the query.
  If no column list is specified, aliases are derived from the body of the view.

  - **[column\_name](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-names#column-alias)**

    The column names must be unique and map to the output columns of the query.
  - **column\_type**

    Specifies the column's data type. Not all data types supported by Azure Databricks are supported by materialized views.
  - **column\_comment**

    An optional `STRING` literal describing the column. This option must be specified along with `column_type`. If the column type is not specified, the column comment is skipped.
  - **[column\_constraint](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-constraint)**

    Adds an informational primary key or informational foreign key constraint to the column in a materialized view.
  - **[MASK clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-column-mask)**

    Adds a column mask function to anonymize sensitive data. See [Row filters and column masks](<../../27_Unity_Catalog/filters_and_masks/_index.md>).
  - **CONSTRAINT expectation\_name EXPECT (expectation\_expr) [ ON VIOLATION { FAIL UPDATE | DROP ROW } ]**

    Adds data quality expectations to the materialized view. These data quality expectations can be tracked over time and accessed through the materialized view's [event log](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/event_log). A `FAIL UPDATE` expectation causes the processing to fail when both creating the materialized view and refreshing it. A `DROP ROW` expectation causes the entire row to be dropped if the expectation is not met. See [Manage data quality with pipeline expectations](<../expectations/_index.md>).

    `expectation_expr` may be composed of literals, column identifiers within the materialized view, and deterministic, built-in SQL functions or operators except:

    - [Aggregate functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-builtin#aggregate-functions)
      - [Analytic window functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-builtin#analytic-window-functions)
      - [Ranking window functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-builtin#ranking-window-functions)
      - Table valued generator functions

    Also `expr` must not contain any [subquery](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-query).

    A materialized view whose definition includes expectations is fully refreshed on each update and does not support incremental refresh. To use incremental refresh, remove the expectations or apply them outside the materialized view definition.
- **table\_constraint**

  When specifying a schema, you can define primary and foreign keys. The constraints are informational and are not enforced. See the [CONSTRAINT clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-constraint) in the SQL language reference.

  Note

  To define table constraints, your pipeline must be a Unity Catalog-enabled pipeline.
- **view\_clauses**

  Optionally specify partitioning, comments, and user defined properties for the materialized view. Each sub clause may only be specified once.

  - **USING DELTA**

    Specifies the data format. The default is DELTA.

    This clause is optional.
  - **USING ICEBERG**

    Creates a materialized view that is compatible with external Iceberg readers. After you create the materialized view, run `REPAIR TABLE <mv_name> SYNC METADATA`. The materialized view is read-only for external Iceberg readers. See [Create a materialized view compatible with external Iceberg readers](<../../21_Tables/iceberg/_index.md>).

    Important

    Managed Iceberg materialized views are in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To enable this feature, reach out to your Databricks account team.
  - **PARTITIONED BY**

    An optional list of one or more columns to use for partitioning in the table. Mutually exclusive with `CLUSTER BY`.

    Liquid clustering provides a flexible, optimized solution for clustering. Consider using `CLUSTER BY` instead of `PARTITIONED BY` for pipelines.
  - **CLUSTER BY**

    Enable liquid clustering on the table and define the columns to use as clustering keys. Use automatic liquid clustering with `CLUSTER BY AUTO`, and Databricks intelligently chooses clustering keys to optimize query performance. Mutually exclusive with `PARTITIONED BY`.

    See [Use liquid clustering for tables](<../../21_Tables/clustering/_index.md>).
  - **LOCATION**

    An optional storage location for table data. If not set, the system defaults to the pipeline storage location.

    This option is only available when publishing to Hive metastore. In Unity Catalog, the location is managed automatically.
  - **COMMENT**

    An optional description for the table.
  - **TBLPROPERTIES**

    An optional list of [table properties](<../properties/_index.md>) for the table.
  - **REFRESH POLICY**

    (Beta) Optionally, sets a refresh policy for the materialized view.

    See [REFRESH POLICY clause (pipelines)](<../ldp_sql_ref_create_materialized_view_refresh.md>).
  - **WITH ROW FILTER**

    Adds a row filter function to the table. Future queries for that table receive a subset of the rows for which the function evaluates to TRUE. This is useful for fine-grained access control, because it allows the function to inspect the identity and group memberships of the invoking user to decide whether to filter certain rows.

    See [`ROW FILTER` clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-row-filter).
- **query**

  A query that defines the dataset for the table.
