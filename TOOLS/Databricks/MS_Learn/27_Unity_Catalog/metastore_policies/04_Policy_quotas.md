---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/metastore_policies/04_Policy_quotas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metastore-level ABAC policies (Beta) - Policy quotas

[← Show policies](<03_Show_policies.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Metastore-level ABAC policies (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Attach ABAC policies at the metastore level in Unity Catalog (Beta) so a single row filter, column mask, GRANT, or DENY policy applies across every catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Resource | Policy type | Limit |
| --- | --- | --- |
| Policies per metastore (all objects) | Row filter / column mask | 10,000 |
| Policies per metastore (all objects) | GRANT / DENY | 10,000 |
| Policies per metastore, attached directly | Row filter / column mask | 100 |
| Policies per metastore, attached directly | GRANT / DENY | 100 |

Row filter and column mask policies share one quota, and GRANT and DENY policies share a separate quota. The two groups are counted independently.

For details about row filter and column mask policy quotas, see [Policy quotas](<../requirements_2c7fc2/01_Compute_requirements.md#policy-quotas>). For details about GRANT policy quotas, see [Policy quotas](<../grant_policies/_index.md>). For details about DENY policy quotas, see [Policy quotas](<../deny_policies/_index.md>).

## Audit logging

Metastore-level policy create, alter, and drop operations are logged under the same `createPolicy`, `deletePolicy`, `getPolicy`, and `listPolicies` actions as other ABAC policies, with `on_securable_type` set to `METASTORE`. See [Audit logging](<../policies/10_Audit_logging.md#audit-logging>) for example audit log queries.
