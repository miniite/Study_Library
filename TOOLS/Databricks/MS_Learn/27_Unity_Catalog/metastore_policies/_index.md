---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/metastore_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metastore-level ABAC policies (Beta)

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies)

<!-- explainer:start -->
> **From Microsoft Learn** - Attach ABAC policies at the metastore level in Unity Catalog (Beta) so a single row filter, column mask, GRANT, or DENY policy applies across every catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Metastore-level attribute-based access control (ABAC) policies are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). You can attach ABAC policies at the metastore, the root of the Unity Catalog [object hierarchy](<../securable_objects/_index.md>), so a single policy applies across every catalog in the metastore.

The metastore is a valid scope for [ABAC policies](<../abac.md>). A policy attached to the metastore applies to every catalog, schema, and object supported by each policy type within the metastore, including objects created after you define the policy. This gives governance teams one place to define organization-wide data protection rules, without configuring or replicating a policy for each catalog. A metastore can't be tagged directly, so tag-based policies match objects by the [governed tags](<../governed_tags/_index.md>) applied to catalogs and lower-level objects.

All four ABAC policy types are supported at the metastore level: row filter, column mask, [GRANT](<../grant_policies/_index.md>), and [DENY](<../deny_policies/_index.md>) (Beta). A metastore-level policy uses the same fields, conditions, and evaluation behavior as any other ABAC policy. Only its scope differs.

You can create and manage metastore-level policies with Catalog Explorer, SQL, or the [REST API](https://docs.databricks.com/api/uc-abac-policies/v1/policy). For an overview of ABAC and core concepts, including governed tags and built-in functions such as `has_tag` and `has_tag_value`, see [Core concepts for attribute-based access control (ABAC)](<../core_concepts/_index.md>).

## Sections (read in order)

1. [Requirements + How metastore-level policies work](<01_Requirements_How_metastore_level_p.md>)
2. [Create a metastore-level policy](<02_Create_a_metastore_level_policy.md>)
3. [Show policies](<03_Show_policies.md>)
4. [Policy quotas](<04_Policy_quotas.md>)
5. [Limitations](<05_Limitations.md>)
