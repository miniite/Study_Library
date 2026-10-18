---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/abac"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Attribute-based access control in Unity Catalog

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about attribute-based access control (ABAC) in Unity Catalog for row filtering and column masking, including policies, governed tags, tutorials, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Attribute-based access control (ABAC) is an access control model in Unity Catalog where access is determined by evaluating **attributes** associated with [securable objects](<securable_objects/_index.md>). These attributes, represented through [governed tags](<governed_tags/_index.md>), are used in **policy** conditions to identify which data a policy should protect.

[Policies](<core_concepts/03_Policies.md#policies>) are attached at a level in the Unity Catalog hierarchy, such as a metastore (Beta), catalog, schema, or table, and are evaluated dynamically. When a securable object has the attributes targeted by a policy, that policy takes effect automatically, so a single policy can enforce consistent access rules across an entire metastore, catalog, or schema.

ABAC supports row and column-level security through [row filter policies](<core_concepts/_index.md>) and [column mask policies](<core_concepts/_index.md>) on tables. ABAC also supports dynamic privilege grants through [GRANT policies](<grant_policies/_index.md>) and explicit privilege denials through [DENY policies](<deny_policies/_index.md>) (Beta), on supported securable types.

The following topics help you get started with ABAC in Unity Catalog.

| Topic | Description |
| --- | --- |
| [Core concepts for attribute-based access control (ABAC)](<core_concepts/_index.md>) | Covers governed tags, policies, UDFs, policy scope, tag inheritance, and how policies are evaluated and enforced at query time. |
| [Create and manage row filter and column mask policies](<policies/_index.md>) | How to create, edit, view, and delete row filter and column mask policies using Catalog Explorer, SQL, and REST APIs. |
| [Metastore-level ABAC policies (Beta)](<metastore_policies/_index.md>) | How to attach policies at the metastore level (Beta) so a single policy applies across every catalog in the metastore. |
| [ABAC GRANT policies](<grant_policies/_index.md>) | How to create and manage GRANT policies for dynamic privilege grants on supported securable types. |
| [ABAC DENY policies (Beta)](<deny_policies/_index.md>) | How to create and manage DENY policies (Beta), which deny the `MANAGE ACCESS CONTROL` privilege on supported securable types. |
| [Row filter and column mask policy evaluation and runtime behavior](<policy_evaluation/_index.md>) | Policy evaluation and enforcement internals and audit logging for tag and policy operations. |
| [Common patterns for row filtering and column masking](<common_patterns/_index.md>) | Reusable patterns for row filtering and column masking, including column masking with identity attributes, masking based on the request context, and `VARIANT`-based UDFs for multi-type masking. |
| [Best practices for ABAC policies](<best_practices.md>) | Recommendations for policy scope, tag taxonomy design, and policy management. |
| [Performance considerations for row filter and column mask policies](<performance/_index.md>) | Performance characteristics of ABAC policies, including UDF complexity, predicate pushdown, and query optimization. |
| [When to use ABAC vs table-level row filters and column masks](<abac_vs_rls_cm.md>) | How to choose between ABAC policies and table-level row filters and column masks, including differences in scope, ownership, and override behavior. |
| [Requirements, quotas, and limitations for row filter and column mask policies](<requirements_2c7fc2/_index.md>) | Compute requirements, policy quotas, and current ABAC limitations including view support and conflict resolution. |
