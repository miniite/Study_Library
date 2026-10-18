---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_sql_ref_create_table_flow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-table-flow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE TABLE ... FLOW (pipelines)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-table-flow)

<!-- explainer:start -->
> **From Microsoft Learn** - Create a managed table in Lakeflow pipeline SQL with the `CREATE TABLE ... FLOW` statement, written by one or more append flows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-table-flow](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-table-flow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Use the `CREATE TABLE ... FLOW` statement to create a managed table in a pipeline, written by one or more [flows](<ldp_sql_ref_create_flow/_index.md>).

## Syntax

```
CREATE TABLE
  table_name
  [ table_specification ]
  [ table_clauses ]
  [ flow_clause ]

table_specification
  ( { column_identifier column_type [column_properties] } [, ...]
    [ CONSTRAINT expectation_name EXPECT (expectation_expr)
        [ ON VIOLATION { FAIL UPDATE | DROP ROW } ] ] [, ...] )

table_clauses
  { PARTITIONED BY (col [, ...]) |
    CLUSTER BY clause |
    LOCATION path |
    COMMENT table_comment |
    TBLPROPERTIES clause |
    WITH { ROW FILTER clause } } [ ... ]

flow_clause
  FLOW INSERT [ONCE] BY NAME query
```

To fan multiple sources into one managed table, declare several flows that target it with [CREATE FLOW (pipelines)](<ldp_sql_ref_create_flow/_index.md>):

```
CREATE FLOW flow_name AS INSERT INTO table_name BY NAME query
```

## Parameters

- **table\_name**

  The name of the managed table to create. If the name is not qualified, the table is created in the pipeline's target schema. The name must not already belong to a streaming table.
- **table\_specification**

  Optionally defines the columns, their types, properties, and descriptions. If omitted, the schema is inferred from the flow query.
- **CONSTRAINT expectation\_name EXPECT (expectation\_expr) [ ON VIOLATION { FAIL UPDATE | DROP ROW } ]**

  Adds data quality expectations to the managed table. These data quality expectations can be tracked over time and accessed through the pipeline's [event log](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/event_log). A `FAIL UPDATE` expectation causes the processing to fail when both creating the table as well as refreshing the table. A `DROP ROW` expectation causes the entire row to be dropped if the expectation is not met. See [Manage data quality with pipeline expectations](<expectations/_index.md>).

  `expectation_expr` can be composed of literals, column identifiers within the table, and deterministic, built-in SQL functions or operators except:

  - [Aggregate functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-builtin#aggregate-functions)
    - [Analytic window functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-builtin#analytic-window-functions)
    - [Ranking window functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-builtin#ranking-window-functions)
    - Table valued generator functions

  Also `expectation_expr` must not contain any [subquery](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-query).
- **PARTITIONED BY (col [, ...])**

  Optionally partitions the table by a subset of columns.
- **CLUSTER BY clause**

  Optionally enables [liquid clustering](<../21_Tables/clustering/_index.md>) on the table. You cannot combine `PARTITIONED BY` and `CLUSTER BY`.
- **LOCATION path**

  An optional storage location for the table data.
- **COMMENT table\_comment**

  A `STRING` literal describing the table.
- **TBLPROPERTIES clause**

  Optionally sets one or more user-defined table properties.
- **WITH ROW FILTER clause**

  Adds a row filter function to the table. Future queries for that table receive a subset of the rows for which the function evaluates to `TRUE`.
- **FLOW INSERT [ONCE] BY NAME query**

  Defines an append flow that inserts the result of `query` into the table, matching result columns to table columns *by name*. `query` can reference batch or streaming sources. `ONCE` runs the flow a single time (for example, for a backfill) rather than on every update. Each named flow processes its input exactly once per pipeline update, identical to `FLOW INSERT BY NAME` on a streaming table.

## Limitations

- Managed tables do not support CDC change flows. `AUTO CDC INTO` (SQL) or `apply_changes` / `apply_changes_from_snapshot` (Python) against a managed table fails with `MANAGED_TABLE_DOES_NOT_SUPPORT_CDC`. For CDC targets, use a [CREATE STREAMING TABLE (pipelines)](<ldp_sql_ref_create_streaming_table/_index.md>) with a flow defined by [CREATE FLOW (pipelines)](<ldp_sql_ref_create_flow/_index.md>).
- Managed tables do not support `FLOW ... REPLACE WHERE`. Only `FLOW INSERT BY NAME` is supported. To recompute and overwrite a targeted subset of a table, create a streaming table and define a `REPLACE WHERE` flow with [CREATE FLOW (pipelines)](<ldp_sql_ref_create_flow/_index.md>). See [Batch processing with REPLACE WHERE flows](<flows_replace_where/_index.md>).
- Managed tables are supported only in pipelines with Unity Catalog. The Hive metastore is not supported.
- You cannot reuse the name of an existing streaming table for a managed table. Drop the streaming table first, or the statement fails with `CANNOT_SWITCH_STREAMING_TABLE_TO_MANAGED_TABLE`.
- `CREATE TABLE ... FLOW` cannot adopt an existing managed table. The target must be a new managed table.

## Examples

```sql
-- Create a managed table populated by an inline append flow from a streaming table
CREATE TABLE output
FLOW INSERT BY NAME SELECT * FROM STREAM(samples.tpch.orders);

-- Create a managed table that ingests files with schema inference and evolution
CREATE TABLE raw_data
FLOW INSERT BY NAME
  SELECT * FROM STREAM read_files('abfss://<container-name>@<storage-account-name>.dfs.core.windows.net/base/path');

-- Create a partitioned managed table from a streaming source
CREATE TABLE events
PARTITIONED BY (bucket)
FLOW INSERT BY NAME
  SELECT id, bucket FROM STREAM read_files('abfss://my_path', format => 'json');

-- Create a managed table with liquid clustering
CREATE TABLE orders_clustered
CLUSTER BY (order_date, customer_id)
FLOW INSERT BY NAME
  SELECT
    o_orderkey   AS order_id,
    o_custkey    AS customer_id,
    o_orderdate  AS order_date,
    o_totalprice AS total_price
  FROM STREAM(samples.tpch.orders);

-- Create a managed table with a data quality expectation that drops violating rows
CREATE TABLE valid_events
  (CONSTRAINT positive_id EXPECT (id > 0) ON VIOLATION DROP ROW)
FLOW INSERT BY NAME
  SELECT id FROM STREAM read_files('s3://bucket/path', format => 'json');
```

## Additional resources

- [CREATE STREAMING TABLE (pipelines)](<ldp_sql_ref_create_streaming_table/_index.md>)
- [CREATE FLOW (pipelines)](<ldp_sql_ref_create_flow/_index.md>)
- [CREATE MATERIALIZED VIEW (pipelines)](<ldp_sql_ref_create_materialized_view/_index.md>)
- [Pipeline SQL language reference](<sql_ref.md>)
- [Lakeflow pipelines Python language reference](<python_ref.md>)
