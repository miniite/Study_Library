---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/unity_catalog/09_Publish_tables_with_row_filters_an"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Unity Catalog with pipelines - Publish tables with row filters and column masks

[← Add, change, or delete data in a streaming table](<08_Add_change_or_delete_data_in_a_str.md>) · [overview ↑](<_index.md>) · section 9/9 of [Use Unity Catalog with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Configure Lakeflow pipelines with Unity Catalog: requirements, Unity Catalog and Hive metastore sources, permissions, lineage, and row filters and column masks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Row filters](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-row-filter) let you specify a function that applies as a filter whenever a table scan fetches rows. These filters ensure that subsequent queries only return rows for which the filter predicate evaluates to true.

[Column masks](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-column-mask) let you mask a column's values whenever a table scan fetches rows. Future queries for that column return the evaluated function's result instead of the column's original value.
For more information on using row filters and column masks, see [Row filters and column masks](<../../27_Unity_Catalog/filters_and_masks/_index.md>).

### Manage row filters and column masks

Row filters and column masks on materialized views and streaming tables should be added, updated, or dropped through the `CREATE OR REFRESH` statement.

For detailed syntax on defining tables with row filters and column masks, see [Pipeline SQL language reference](<../sql_ref.md>) and [Lakeflow pipelines Python language reference](<../python_ref.md>).

### Row filter and column mask behavior

The following are important details when using row filters or column masks in a pipeline:

- **Refresh as owner**: When a pipeline update refreshes a materialized view or streaming table, row filter and column mask functions run with the pipeline owner's rights. This means the table refresh uses the security context of the user who created the pipeline. Functions that check user context (such as `CURRENT_USER` and `IS_MEMBER`) are evaluated using the pipeline owner's user context.
- **Query**: When querying a materialized view or streaming table, functions that check user context (such as `CURRENT_USER` and `IS_MEMBER`) are evaluated using the invoker's user context. This approach enforces user-specific data security and access controls based on the current user's context.

### Audit row filters and column masks

Use `DESCRIBE EXTENDED`, `INFORMATION_SCHEMA`, or the Catalog Explorer to examine the existing row filters and column masks that apply to a given materialized view or streaming table. This functionality allows users to audit and review data access and protection measures on materialized views and streaming tables.
