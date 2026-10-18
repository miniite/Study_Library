---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/core_concepts/01_What_is_ABAC"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for attribute-based access control (ABAC) - What is ABAC?

[← overview](<_index.md>) · [Governed tags →](<02_Governed_tags.md>) · section 1/11 of [Core concepts for attribute-based access control (ABAC)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - Learn ABAC core concepts: governed tags, policies, UDFs, policy scope, tag inheritance, separation of duties, and benefits in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Attribute-based access control (ABAC)** is a dynamic access control model where access decisions are based on policies evaluated against attributes associated with securable objects. In Unity Catalog, these attributes are represented through [governed tags](<../governed_tags/_index.md>). These governed tags are used in policy conditions to match data objects within a given scope, such as a catalog or a schema. This allows a single policy to apply automatically across multiple data objects that meet its conditions.

For example, an ABAC policy might mask all columns tagged `PII` for tables within schemas tagged `HR`. As new data objects are created and tagged, the policy applies automatically without requiring separate policy definitions for each object.

ABAC supports row and column-level security through **row filter policies** and **column mask policies** on tables. Row filter policies restrict which rows a user can see. Column mask policies control how column values are presented to users. For a comparison with [table-level row filters and column masks](<../filters_and_masks/_index.md>), see [When to use ABAC vs table-level row filters and column masks](<../abac_vs_rls_cm.md>).

ABAC also supports dynamic privilege grants through **GRANT policies**, on supported securable types. See [ABAC GRANT policies](<../grant_policies/_index.md>).

ABAC can also explicitly deny privileges through **DENY policies** (Beta), currently scoped to the `MANAGE ACCESS CONTROL` privilege. A DENY policy always takes precedence over any grant. See [ABAC DENY policies (Beta)](<../deny_policies/_index.md>).
