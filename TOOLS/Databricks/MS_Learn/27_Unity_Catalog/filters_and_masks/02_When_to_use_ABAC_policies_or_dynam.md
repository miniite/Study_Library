---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/filters_and_masks/02_When_to_use_ABAC_policies_or_dynam"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row filters and column masks - When to use ABAC policies or dynamic views instead

[← What are row filters?](<01_What_are_row_filters.md>) · [How to apply row filters and column masks →](<03_How_to_apply_row_filters_and_colum.md>) · section 2/6 of [Row filters and column masks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to govern your data at the row and column level using row filters and column masks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog provides two related mechanisms for row-level and column-level access control:

- **[ABAC policies](<../abac.md>)** attach at the catalog or schema level and apply automatically to tables and columns based on governed tags. Use ABAC when you need consistent rules across many tables, separation of duties between policy authors and data stewards, or automatic coverage of new tables as they are tagged. For a side-by-side comparison with table-level row filters and column masks, see [When to use ABAC vs table-level row filters and column masks](<../abac_vs_rls_cm.md>).
- **[Dynamic views](<../../06_Data_guides/dynamic.md>)** wrap one or more base tables in a SQL view that filters rows, masks columns, or reshapes data, typically gated by group-membership functions like `is_account_group_member()`. Use dynamic views when you want to expose a curated, transformed, or joined version of your data to users who don't have access to the underlying tables. Example use cases include sharing a redacted slice of a fact table with an analyst group, or combining columns from multiple tables into a single secure layer.

| Approach | Applies to | Managed using | Best used for |
| --- | --- | --- | --- |
| **Table-level row filters and column masks** | Individual tables and columns | `ALTER TABLE` by the table owner or a user with `MANAGE` | Table-specific logic |
| **ABAC policies** | Tables and columns matched by tag conditions | `CREATE POLICY` attached to a catalog, schema, or table by its owner or a user with `MANAGE` | Centralized rules applied automatically across many tables |
| **Dynamic views** | A view built from one or more base tables | SQL logic in the view definition | Sharing a curated or transformed version of the data |

For a more detailed comparison with dynamic views and ABAC policies, see [When to use ABAC vs table-level row filters and column masks](<../abac_vs_rls_cm.md>).
