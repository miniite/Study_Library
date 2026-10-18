---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_sql_ref_create_streaming_table/03_Required_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-streaming-table"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE STREAMING TABLE (pipelines) - Required permissions

[← Parameters](<02_Parameters.md>) · [Examples →](<04_Examples.md>) · section 3/4 of [CREATE STREAMING TABLE (pipelines)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Create a streaming table in Lakeflow pipelines SQL with the `CREATE STREAMING TABLE` statement, backed by a pipeline for incremental data processing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-streaming-table](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-streaming-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The run-as user for a pipeline must have the following permissions:

- `SELECT` privilege over the base tables referenced by the streaming table.
- `USE CATALOG` privilege on the parent catalog and the `USE SCHEMA` privilege on the parent schema.
- `CREATE MATERIALIZED VIEW` privilege on the schema for the streaming table.

For a user to be able to update the pipeline the streaming table is defined within, they require:

- `USE CATALOG` privilege on the parent catalog and the `USE SCHEMA` privilege on the parent schema.
- Ownership of the streaming table or `REFRESH` privilege on the streaming table.
- The owner of the streaming table must have the `SELECT` privilege over the base tables referenced by the streaming table.

For a user to be able to query the resulting streaming table, they require:

- `USE CATALOG` privilege on the parent catalog and the `USE SCHEMA` privilege on the parent schema.
- `SELECT` privilege over the streaming table.

## Limitations

- Only table owners can refresh streaming tables to get the latest data.
- `ALTER TABLE` commands are disallowed on streaming tables. The definition and properties of the table should be altered through the `CREATE OR REFRESH` or [ALTER STREAMING TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-streaming-table) statement.
- Evolving the table schema through DML commands like `INSERT INTO`, and `MERGE` is not supported.
- The following commands are not supported on streaming tables:
  - `CREATE TABLE ... CLONE <streaming_table>`
  - `COPY INTO`
  - `ANALYZE TABLE`
  - `RESTORE`
  - `TRUNCATE`
  - `GENERATE MANIFEST`
  - `[CREATE OR] REPLACE TABLE`
- Renaming the table or changing the owner is not supported.
