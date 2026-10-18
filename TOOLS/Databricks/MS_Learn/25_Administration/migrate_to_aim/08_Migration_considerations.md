---
id: "TOOLS/Databricks/MS_Learn/25_Administration/migrate_to_aim/08_Migration_considerations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to automatic identity management with Microsoft Entra ID - Migration considerations

[← Disable SCIM provisioning](<07_Disable_SCIM_provisioning.md>) · [overview ↑](<_index.md>) · section 8/8 of [Migrate to automatic identity management with Microsoft Entra ID](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to migrate your Databricks account from SCIM provisioning to automatic identity management with Microsoft Entra ID.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Nested groups must be explicitly assigned to a workspace

When using nested Microsoft Entra ID groups, child groups are not automatically available for resource sharing within a workspace. To grant a child group permissions on workspace objects such as notebooks or queries, you must assign that child group directly to the workspace, even if its parent group is already assigned.

For example, if parent group P contains child group C, and only P is assigned to the workspace, C cannot be granted permissions on workspace resources until C itself is also assigned.

### Group members are provisioned on a just-in-time basis

Unlike SCIM, automatic identity management does not proactively sync group memberships into Azure Databricks. Group members are provisioned when they have activity in Azure Databricks (for example, by logging in) or when an account admin or workspace admin explicitly adds them.

### Deleted users are not immediately deactivated

When a user is deleted from Microsoft Entra ID, they continue to appear as active in Azure Databricks. They cannot log in, but their status is not automatically updated.

### Email address changes create new users

If a user's email address changes in Microsoft Entra ID (for example, `alice@example.com` becomes `alice-new@example.com`), automatic identity management creates a new user in Azure Databricks rather than updating the existing record. This is consistent with current SCIM behavior. For email address changes, contact Databricks Support.

### SCIM API does not return members provisioned through automatic identity management

The SCIM `GET /groups/{id}` API returns only group members provisioned through the Azure Databricks UI or SCIM. It does not return users who were provisioned through automatic identity management or users who exist in Microsoft Entra ID but have not yet been provisioned in Azure Databricks.

### Unity Catalog permissions require provisioned identities

Unity Catalog permission-granting APIs cannot reference identities that have not yet been provisioned in Azure Databricks. Before granting permissions to an identity, provision it by reading the corresponding external identity resource: the [external user](https://docs.databricks.com/api/iam/v2/account-external-user), [external group](https://docs.databricks.com/api/iam/v2/account-external-group), or [external service principal](https://docs.databricks.com/api/iam/v2/account-external-service-principal) API. Reading the resource resolves the identity against Microsoft Entra ID and provisions it in Azure Databricks. After the identity is provisioned, you can grant permissions as usual.

Functions that reference a principal by name, such as `is_account_group_member()`, also require the principal to be provisioned first.

### Workspace-local groups are not managed by automatic identity management

Automatic identity management does not manage workspace-local groups. Workspace-local groups and their assigned permissions continue to work, but membership updates must be handled outside of automatic identity management.

Databricks recommends migrating workspace-local groups to account-level groups so that automatic identity management can manage their memberships. See [Migrate workspace-local groups to account groups](<../workspace_local_groups.md#migrate>).
