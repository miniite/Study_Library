---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/common_patterns"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Common patterns for row filtering and column masking

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns)

<!-- explainer:start -->
> **From Microsoft Learn** - Common patterns for ABAC row filtering and column masking: type-safe masks, VARIANT for multi-type masking, fallback rules, and UDF examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes common patterns for implementing ABAC row filter and column mask policies.

- For overall concepts, see [Core concepts for attribute-based access control (ABAC)](<../core_concepts/_index.md>).
- For policy syntax, see [Create and manage row filter and column mask policies](<../policies/_index.md>).
- For GRANT policies, see [ABAC GRANT policies](<../grant_policies/_index.md>).
- If your environment uses RBAC, see [Use RBAC with ABAC](<../../26_Security_compliance/abac_interaction/_index.md>) for how identity functions behave when users assume a role, and patterns that combine RBAC with ABAC.

## Sections (read in order)

1. [Cast-compatible masking functions](<01_Cast_compatible_masking_functions.md>)
2. [Masking multiple column types with a single function](<02_Masking_multiple_column_types_with.md>)
3. [Prevent access until sensitive columns are tagged](<03_Prevent_access_until_sensitive_col.md>)
4. [Consistent hashing (deterministic pseudonymization)](<04_Consistent_hashing_deterministic_p.md>)
5. [Mask a column based on attributes of the querying user](<05_Mask_a_column_based_on_attributes.md>)
6. [Restrict access for external agents acting on behalf of a user](<06_Restrict_access_for_external_agent.md>)
7. [Row filtering across multiple related columns](<07_Row_filtering_across_multiple_rela.md>)
8. [Lookup tables in ABAC policy UDFs](<08_Lookup_tables_in_ABAC_policy_UDFs.md>)
