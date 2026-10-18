---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/deny_policies/01_Compute_requirements_What_is_a_DEN"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC DENY policies (Beta) - Compute requirements + What is a DENY policy

[← overview](<_index.md>) · [What does it mean to deny MANAGE ACCESS CONTROL? →](<02_What_does_it_mean_to_deny_MANAGE_A.md>) · section 1/8 of [ABAC DENY policies (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Azure Databricks Unity Catalog ABAC DENY policies (Beta) explicitly deny the MANAGE ACCESS CONTROL privilege on securable objects based on governed tags, always taking precedence over grants.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Compute requirements

Using SQL to create, modify, or drop DENY policies requires a [classic compute resource](<../../18_Compute/use_compute.md>) running Databricks Runtime 18 LTS or above.

Note

Databricks Runtime 18 is newer than Databricks Runtime 18.0, 18.1, and 18.2. Features that would previously have shipped as a later numbered version now ship as dated updates to Databricks Runtime 18 instead. For details, see [About unified release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/18#unified-format).

A DENY policy is an attribute-based access control policy that explicitly denies a Unity Catalog privilege to specified principals on the [securable objects](<../permissions_concepts/01_Securable_objects.md#securable-objects>) whose governed tags match the policy's condition. Unity Catalog evaluates the policy's `WHEN` condition against the governed tags on each securable object in the policy's scope every time access is checked, and denies the privilege on every securable object that matches.

A DENY policy takes precedence over any grant of the same privilege and cannot be overridden by an individual grant.

A DENY policy is governed by the following rules:

- **DENY always takes precedence.** A DENY policy overrides any grant of the same privilege, including grants held through inheritance, group membership, or implicitly through [object ownership](<../permissions_concepts/03_Ownership.md#ownership>). No individual grant can override an active DENY.
- **[Metastore admins](<../admin_privileges/04_Metastore_admins.md#metastore-admins>) are always implicitly exempt.** A metastore admin is never affected by a DENY policy for `MANAGE ACCESS CONTROL`, including a metastore-level DENY policy, which ensures there is always a path to modify or remove any DENY policy.
- **DENY inherits downward.** The denial itself inherits down the object hierarchy the same way grants follow [privilege inheritance](<../permissions_concepts/_index.md>). A DENY policy on a catalog denies the privilege on every current and future object within that catalog, and a DENY policy on a schema denies it on every current and future object within that schema.
- **Overlapping DENY policies are combined, and the most restrictive outcome applies.** When multiple DENY policies apply to the same principal, their effects are unioned. One DENY policy cannot exempt a principal that another DENY policy targets. If any applicable policy denies the privilege, it is denied.
- **DENY policies are independent of grants.** Unlike a `REVOKE`, which only removes a privilege that was explicitly granted, a DENY policy does not depend on an existing grant. You can deny a privilege that was never granted, and removing a grant does not remove a DENY policy. A DENY policy remains in effect until it is explicitly dropped.

DENY policies can reference either [governed tags you create yourself](<../governed_tags/_index.md>) or [system tags](<../../06_Data_guides/tags/02_Governed_tags.md#system-tags>) predefined by Azure Databricks in their conditions.

DENY policies differ from row filter and column mask policies in two ways:

- Row filter and column mask policies restrict the content of data a user can already access. DENY policies determine whether a principal can perform an action, such as managing access control, at all.
- Row filter and column mask policies require a user-defined function (UDF) to implement the filter or mask. DENY policies do not use UDFs. The condition is expressed inline in the policy definition.
