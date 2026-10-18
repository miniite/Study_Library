---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policy_evaluation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row filter and column mask policy evaluation and runtime behavior

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how ABAC policies are evaluated at query time, how multiple policy conflicts are handled, type casting, and fail-closed behavior in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This page describes evaluation and runtime behavior for row filter and column mask policies, which use UDFs and are enforced by the Databricks Runtime during query execution. For GRANT policies, see [ABAC GRANT policies](<../grant_policies/_index.md>). For DENY policies (Beta), see [ABAC DENY policies (Beta)](<../deny_policies/_index.md>).

This page explains how ABAC policies are evaluated at query time, including:

- When policies conflict
- How column mask type casting works
- What safeguards prevent data exposure when tags or functions that a policy depends on are deleted

## Sections (read in order)

1. [Policy evaluation and enforcement](<01_Policy_evaluation_and_enforcement.md>)
2. [Fail-closed design](<02_Fail_closed_design.md>)
3. [Context attribute conditions](<03_Context_attribute_conditions.md>)
4. [Conflicting filters and masks](<04_Conflicting_filters_and_masks.md>)
5. [Automatic type casting for column masks](<05_Automatic_type_casting_for_column.md>)
