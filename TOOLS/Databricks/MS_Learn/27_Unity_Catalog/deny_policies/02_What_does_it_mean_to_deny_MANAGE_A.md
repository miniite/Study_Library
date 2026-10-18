---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/deny_policies/02_What_does_it_mean_to_deny_MANAGE_A"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC DENY policies (Beta) - What does it mean to deny MANAGE ACCESS CONTROL?

[← Compute requirements + What is a DENY policy](<01_Compute_requirements_What_is_a_DEN.md>) · [Supported securable types and privileges →](<03_Supported_securable_types_and_priv.md>) · section 2/8 of [ABAC DENY policies (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Azure Databricks Unity Catalog ABAC DENY policies (Beta) explicitly deny the MANAGE ACCESS CONTROL privilege on securable objects based on governed tags, always taking precedence over grants.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`MANAGE ACCESS CONTROL` is a child of the `MANAGE` privilege that governs access management, such as granting and revoking privileges, transferring ownership, and managing [ABAC policies](<../abac.md>). It can be denied, but not granted. For details, see [MANAGE ACCESS CONTROL](<../privileges_reference/_index.md>).

DENY policies can be used to deny the `MANAGE ACCESS CONTROL` privilege to prevent specified principals, including object owners, from performing access-management operations on the objects in a policy's scope. It removes the access-management capabilities this privilege governs, regardless of how a principal holds them, whether through the `MANAGE` privilege or implicitly through object ownership.

On the affected objects, a denied principal loses the ability to:

- Grant and revoke privileges.
- Change object ownership.
- Author and manage [ABAC policies](<../abac.md>).
- Configure [access request destinations](<../access_request_destinations.md>).
- Manage [workspace-catalog bindings](<../workspace_catalog_binding.md>), if the privilege is denied at the catalog level.

Denying `MANAGE ACCESS CONTROL` does not remove a principal's ability to view object metadata. A principal with `MANAGE` or an object owner can still see that the object exists, and can still exercise every other capability that `MANAGE`, their other privileges, or ownership provide. They lose only the access-management abilities listed above.

Denying `MANAGE ACCESS CONTROL` does not close every path through which a principal can share data. See [Considerations for data sharing](#data-sharing-considerations).

### DENY policy examples

The following policy denies `MANAGE ACCESS CONTROL` on every table tagged `sensitive` in `catalog_a` to all account users, except the `data_admins` group. Affected principals, including table owners, lose the ability to grant or revoke privileges, change ownership, or manage row filters and column masks on those tables:

```sql
CREATE POLICY deny_manage_access_control_sensitive_tables
ON CATALOG catalog_a
COMMENT 'Prevent non-admins from managing permissions on sensitive tables'
TO `account users`
EXCEPT `data_admins`
DENY MANAGE ACCESS CONTROL
FOR TABLES
WHEN has_tag('sensitive');
```

The following policy denies `MANAGE ACCESS CONTROL` on all schemas in `catalog_a` to a designated group, except `data_admins`. Because DENY inherits downward, affected principals also lose the ability to manage access on the objects within those schemas:

```sql
CREATE POLICY deny_designated_users_catalog_access
ON CATALOG catalog_a
COMMENT 'Prevent designated users from managing access on catalog objects'
TO `designated_users`
EXCEPT `data_admins`
DENY MANAGE ACCESS CONTROL
FOR SCHEMAS;
```
