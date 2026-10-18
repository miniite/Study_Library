---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/filters_and_masks/01_What_are_row_filters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row filters and column masks - What are row filters?

[← overview](<_index.md>) · [When to use ABAC policies or dynamic views instead →](<02_When_to_use_ABAC_policies_or_dynam.md>) · section 1/6 of [Row filters and column masks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to govern your data at the row and column level using row filters and column masks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Row filters restrict which rows a user can see in a table. The filter is a SQL user-defined function (UDF) that evaluates each row at query time. Rows where the function returns `FALSE` are excluded from query results. This is commonly used for row-level security. For example, you can restrict users to records from a specific region, department, or account.

Table-level row filters are bound to a single table using `ALTER TABLE ... SET ROW FILTER` and managed by the table owner. For consistent row filtering across many tables, use [ABAC policies](<../policies/_index.md>) instead.

## What are column masks?

Column masks control what values a user sees for specific columns. The mask is a SQL UDF that takes the column value as input and returns the original value or a masked version. The return type must match or be castable to the column's data type. Each column can have one mask. Column masks can take other columns as inputs to vary behavior based on multiple attributes.

Table-level column masks are bound to a column using `ALTER TABLE ... ALTER COLUMN ... SET MASK` and managed by the table owner. They apply only to that column on that table. For consistent column masking across many tables, use [ABAC policies](<../policies/_index.md>) instead.
