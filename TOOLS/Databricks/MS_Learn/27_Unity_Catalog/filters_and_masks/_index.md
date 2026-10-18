---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/filters_and_masks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row filters and column masks

**Learn page, split into 6 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to govern your data at the row and column level using row filters and column masks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Row filters and column masks are Unity Catalog access controls that restrict the rows and column values a user can see at query time. This page describes the *table-level* form of these controls, which are configured directly on individual tables using SQL and managed by the table owner. For consistent row filtering and column masking across many tables, [ABAC policies](<../policies/_index.md>) are the recommended approach. They attach at the catalog or schema level and apply automatically based on governed tags.

Tip

Databricks recommends [ABAC policies](<../policies/_index.md>) when you need consistent row filtering and column masking across many tables. ABAC policies attach at the catalog or schema level and apply automatically based on governed tags, rather than requiring per-table configuration.

## Sections (read in order)

1. [What are row filters?](<01_What_are_row_filters.md>)
2. [When to use ABAC policies or dynamic views instead](<02_When_to_use_ABAC_policies_or_dynam.md>)
3. [How to apply row filters and column masks](<03_How_to_apply_row_filters_and_colum.md>)
4. [Performance recommendations](<04_Performance_recommendations.md>)
5. [Data type mismatch behavior](<05_Data_type_mismatch_behavior.md>)
6. [Limitations](<06_Limitations.md>)
