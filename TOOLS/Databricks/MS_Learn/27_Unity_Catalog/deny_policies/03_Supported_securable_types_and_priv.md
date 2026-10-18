---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/deny_policies/03_Supported_securable_types_and_priv"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC DENY policies (Beta) - Supported securable types and privileges

[← What does it mean to deny MANAGE ACCESS CONTROL?](<02_What_does_it_mean_to_deny_MANAGE_A.md>) · [Create a DENY policy →](<04_Create_a_DENY_policy.md>) · section 3/8 of [ABAC DENY policies (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Azure Databricks Unity Catalog ABAC DENY policies (Beta) explicitly deny the MANAGE ACCESS CONTROL privilege on securable objects based on governed tags, always taking precedence over grants.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

DENY policies support one privilege, `MANAGE_ACCESS_CONTROL`, on the following securable types. A policy applies to one securable type. Unity Catalog validates the privilege against the securable type when you create the policy.

| Securable type | `MANAGE_ACCESS_CONTROL` |
| --- | --- |
| Catalog | ✓ |
| Schema | ✓ |
| Table | ✓ |
| Volume | ✓ |
| Function | ✓ |
| Model | ✓ |
| Secret | ✓ |

This is the list of securable types supported in the `FOR` clause. When a policy is attached to a catalog or schema, the DENY inherits to all objects within that catalog or schema, even objects whose type is not supported by the `FOR` clause.

In SQL, use the plural securable type after `FOR`, such as `DENY MANAGE ACCESS CONTROL FOR TABLES` or `FOR SCHEMAS`. Singular forms are not accepted. In the REST API, set `for_securable_type` to the singular form, for example `TABLE`.
