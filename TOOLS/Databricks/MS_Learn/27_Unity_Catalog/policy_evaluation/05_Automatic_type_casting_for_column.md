---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policy_evaluation/05_Automatic_type_casting_for_column"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row filter and column mask policy evaluation and runtime behavior - Automatic type casting for column masks

[← Conflicting filters and masks](<04_Conflicting_filters_and_masks.md>) · [overview ↑](<_index.md>) · section 5/5 of [Row filter and column mask policy evaluation and runtime behavior](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how ABAC policies are evaluated at query time, how multiple policy conflicts are handled, type casting, and fail-closed behavior in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks automatically casts both the input and output of column mask functions resolved from ABAC policies. The input column value is cast to match the mask function's parameter type, and the function output is cast to match the target column's data type. This ensures type consistency and reliable query behavior when masking columns. Automatic casting works as follows:

1. **Masking function execution**: When policy evaluation determines that masking applies, the masking function executes on the matching column values.
2. **Automatic type casting**: Azure Databricks casts the input column value to match the function's parameter type, and casts the function output to match the target column's data type.
3. **Result return**: The properly typed result is returned to the query.

If the input or output types aren't compatible, the cast fails and the query returns a runtime error. Casting follows ANSI SQL standards for `CAST` operations ([full compatibility details](https://docs.databricks.com/aws/en/sql/language-manual/functions/cast#returns)), with one addition that isn't supported in general SQL: ABAC column mask and row filter policies can cast complex-type columns to `VARIANT`. `STRUCT` columns are supported on Databricks Runtime 18.1 and above, and `ARRAY` and `MAP<STRING, ...>` columns on Databricks Runtime 19 and above. See [Mask STRUCT, ARRAY, and MAP columns](<../common_patterns/_index.md>).

You must ensure mask functions return types compatible with target columns. See [Cast-compatible masking functions](<../common_patterns/_index.md>) for examples and the `VARIANT` approach for flexible masking across column types.
