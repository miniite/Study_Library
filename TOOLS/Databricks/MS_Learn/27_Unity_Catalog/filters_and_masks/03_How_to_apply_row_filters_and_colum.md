---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/filters_and_masks/03_How_to_apply_row_filters_and_colum"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row filters and column masks - How to apply row filters and column masks

[← When to use ABAC policies or dynamic views instead](<02_When_to_use_ABAC_policies_or_dynam.md>) · [Performance recommendations →](<04_Performance_recommendations.md>) · section 3/6 of [Row filters and column masks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to govern your data at the row and column level using row filters and column masks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Apply row filters and column masks in one of the following ways:

- **Using ABAC policies** (recommended): Apply filters and masks centrally using governed tags and reusable policies. ABAC scales across catalogs and schemas and can be defined by higher-level admins, so table owners can't override or remove them. Policy logic is also evaluated more efficiently than table-specific UDFs. See [Attribute-based access control in Unity Catalog](<../abac.md>).
- **Manual assignment per table**: Apply filters and masks by assigning UDFs directly to individual tables and columns. This allows fine-grained, table-specific control but is harder to scale and maintain. See [Manually apply row filters and column masks](<../manually_apply/_index.md>).
