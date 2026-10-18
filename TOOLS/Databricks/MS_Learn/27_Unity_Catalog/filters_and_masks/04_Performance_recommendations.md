---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/filters_and_masks/04_Performance_recommendations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row filters and column masks - Performance recommendations

[← How to apply row filters and column masks](<03_How_to_apply_row_filters_and_colum.md>) · [Data type mismatch behavior →](<05_Data_type_mismatch_behavior.md>) · section 4/6 of [Row filters and column masks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to govern your data at the row and column level using row filters and column masks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Row filters and column masks control data visibility by ensuring that users cannot view base table values before filtering or masking is applied. When the query engine must choose between optimization and protecting against information leakage from filtered or masked values, it always makes the secure choice, which can affect query performance. To minimize that impact:

- **Use simple UDFs.** Functions with fewer expressions perform better. Prefer simple `CASE` expressions over mapping tables or expression subqueries.
- **Limit the number of distinct column masks on large tables.** Each distinct mask is evaluated during queries. Apply masks only to truly sensitive columns and reuse masking functions where possible.
- **Reduce the number of UDF arguments.** Azure Databricks cannot optimize away column references that come from UDF arguments, even if those columns are not used in the query. Use UDFs with fewer arguments where possible.
- **Avoid row filters with too many `AND` conjuncts.** Only one distinct row filter can resolve at runtime for a given user and table, so a common pattern is to combine logic with `AND`. The more conjuncts you add, the more likely the combined filter includes one of the patterns warned about above. Use fewer conjuncts where possible.
- **Use deterministic expressions that cannot throw errors.** Expressions that can throw errors (such as ANSI division) prevent the SQL compiler from pushing operations down in the query plan, because errors like "division by zero" could reveal information about values before filtering or masking. Use deterministic expressions that never throw errors, such as `try_divide`.
- **Prefer SQL to Python UDFs.** Python UDFs are less performant than SQL and offer fewer optimization opportunities. If you must use Python, mark the UDF as `DETERMINISTIC` when applicable, which also lets filters run before the mask. See [Use deterministic, error-safe expressions](<../performance/_index.md>).

For full UDF performance guidance (including predicate pushdown and engine-level optimization details), see [Performance considerations for row filter and column mask policies](<../performance/_index.md>). Most of the guidance there applies equally to manually-applied row filters and column masks. For example UDFs, see [Common patterns for row filtering and column masking](<../common_patterns/_index.md>).
