---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_sql_ref_create_materialized_view/02_Required_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-materialized-view"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE MATERIALIZED VIEW (pipelines) - Required permissions

[← Syntax + Parameters](<01_Syntax_Parameters.md>) · [Limitations →](<03_Limitations.md>) · section 2/4 of [CREATE MATERIALIZED VIEW (pipelines)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Create a materialized view in a pipeline with the `CREATE MATERIALIZED VIEW` SQL statement. Each pipeline update recalculates its results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-materialized-view](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-materialized-view); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The run-as user for a pipeline must have the following permissions:

- `SELECT` privilege over the base tables referenced by the materialized view.
- `USE CATALOG` privilege on the parent catalog and the `USE SCHEMA` privilege on the parent schema.
- `CREATE TABLE` and `CREATE MATERIALIZED VIEW` privileges on the schema containing the materialized view.

For a user to be able to update the pipeline the materialized view is defined within, they require:

- `USE CATALOG` privilege on the parent catalog and the `USE SCHEMA` privilege on the parent schema.
- Ownership of the materialized view or `REFRESH` privilege on the materialized view.
- The owner of the materialized view must have the `SELECT` privilege over the base tables referenced by the materialized view.

For a user to be able to query the resulting materialized view, they require:

- `USE CATALOG` privilege on the parent catalog and the `USE SCHEMA` privilege on the parent schema.
- `SELECT` privilege over the materialized view.
