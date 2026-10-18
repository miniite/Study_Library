---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/metastore_policies/01_Requirements_How_metastore_level_p"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metastore-level ABAC policies (Beta) - Requirements + How metastore-level policies work

[← overview](<_index.md>) · [Create a metastore-level policy →](<02_Create_a_metastore_level_policy.md>) · section 1/5 of [Metastore-level ABAC policies (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Attach ABAC policies at the metastore level in Unity Catalog (Beta) so a single row filter, column mask, GRANT, or DENY policy applies across every catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

### Compute requirements

Using SQL to create, modify, or drop metastore-level policies requires compute running [Databricks Runtime 19](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/19) or above.

### Permission requirements

- Creating, updating, and deleting metastore-level policies requires the [metastore admin](<../admin_privileges/04_Metastore_admins.md#metastore-admins>) role.
- Listing and viewing metastore-level policies requires `READ METADATA` or the metastore admin role.

A metastore-level policy inherits down the object hierarchy using the same rules as other ABAC policies:

- **A single policy covers the whole metastore.** A policy attached to the metastore evaluates against every object of the type named in the `FOR` clause across all catalogs and schemas in the metastore.
- **New catalogs are covered automatically.** A catalog created after the policy is defined is covered when it matches the policy's conditions, with no action from the catalog owner or admin.
- **Behavior matches lower-level policies.** Metastore-level policies preserve the standard capabilities and evaluation behavior of each policy type, such as DENY precedence, workspace bindings, and row filter composition. There is no evaluation logic unique to the metastore scope.

A metastore can't be tagged directly, so if a metastore-level policy uses a tag condition, apply the governed tag to each catalog or lower-level object you want the policy to match.

### Supported policy targets

A metastore-level policy can apply to (`FOR`) every securable type that its policy type supports at the catalog level:

- Row filter and column mask policies apply `FOR TABLES`, which includes streaming tables, materialized views, and views (Beta).
- GRANT policies apply to the securable types listed in [Supported securable types and privileges](<../grant_policies/_index.md>).
- DENY policies apply to the securable types listed in [Supported securable types and privileges](<../deny_policies/_index.md>).

GRANT and DENY policies can't target non-catalog objects in the metastore, such as external locations, storage credentials, shares, recipients, providers, and connections. See [Limitations](#limitations).
