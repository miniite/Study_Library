---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policy_evaluation/03_Context_attribute_conditions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row filter and column mask policy evaluation and runtime behavior - Context attribute conditions

[← Fail-closed design](<02_Fail_closed_design.md>) · [Conflicting filters and masks →](<04_Conflicting_filters_and_masks.md>) · section 3/5 of [Row filter and column mask policy evaluation and runtime behavior](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how ABAC policies are evaluated at query time, how multiple policy conflicts are handled, type casting, and fail-closed behavior in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Context attribute functions (`has_context_attribute` and `has_context_attribute_value`) resolve as follows:

- `request.client_id` is present only on some request paths. It is set for on-behalf-of requests made through an OAuth application, and is absent otherwise. `request.is_on_behalf_of` is present with a value of `'true'` or `'false'`, or is absent on unsupported compute paths.
- When a recognized attribute isn't present in the request, the function returns `false` (it does not raise an error). Phrase conditions so that this outcome restricts access rather than grants it.
- A key that isn't a recognized `request.*` attribute, such as a misspelled key, raises an evaluation error rather than resolving to `false`. Use the exact names `request.client_id` and `request.is_on_behalf_of`.

If you disable the **UC ABAC Context Attributes** preview while row filter or column mask policies that use these functions still exist, queries against the affected data fail with `UC_ABAC_CONTEXT_ATTRIBUTE_FUNCTIONS_DISABLED` rather than silently returning no rows. Policy management is not affected. You can still list, alter, and drop policies. Remove or rewrite context attribute policies before you disable the feature.
