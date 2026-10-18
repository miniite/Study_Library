---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_sql_ref_create_materialized_view/03_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-materialized-view"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE MATERIALIZED VIEW (pipelines) - Limitations

[← Required permissions](<02_Required_permissions.md>) · [Examples →](<04_Examples.md>) · section 3/4 of [CREATE MATERIALIZED VIEW (pipelines)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Create a materialized view in a pipeline with the `CREATE MATERIALIZED VIEW` SQL statement. Each pipeline update recalculates its results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-materialized-view](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-create-materialized-view); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- When a materialized view with a `sum` aggregate over a NULL-able column has the last non-NULL value removed from that column - and thus only `NULL` values remain in that column - the materialized view's resultant aggregate value returns zero instead of `NULL`.
- Column-reference does not require an alias. Non-column reference expressions require an alias, as in the following example:
  - Allowed: `SELECT col1, SUM(col2) AS sum_col2 FROM t GROUP BY col1`
  - Not Allowed: `SELECT col1, SUM(col2) FROM t GROUP BY col1`
- `NOT NULL` must be manually specified along with `PRIMARY KEY` in order to be a valid statement.
- Materialized views do not support identity columns or surrogate keys.
- Materialized views do not support `OPTIMIZE` and `VACUUM` commands. Maintenance happens automatically.
- Renaming the table or changing the owner is not supported.
- Generated columns, identity columns, and default columns are not supported.
