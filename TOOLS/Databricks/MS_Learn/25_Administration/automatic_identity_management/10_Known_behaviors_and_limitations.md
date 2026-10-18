---
id: "TOOLS/Databricks/MS_Learn/25_Administration/automatic_identity_management/10_Known_behaviors_and_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic identity management - Known behaviors and limitations

[← Audit automatic identity management events](<09_Audit_automatic_identity_managemen.md>) · [overview ↑](<_index.md>) · section 10/10 of [Automatic identity management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Learn how Azure Databricks automatically syncs users, service principals, and groups from your identity provider without SCIM provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes behaviors that might not be immediately obvious when working with automatic identity management.

Group creation and workspace assignment

When automatic identity management syncs groups from your identity provider, it automatically creates them at the account level. These events appear in audit logs as `createGroup` operations tagged with `endpoint: "autoUserCreation"`. Account-level group creation is automatic, but workspace assignment is a separate manual step. Members of a synced group gain workspace access only after an account admin assigns the group to a workspace. Automatic identity management controls group membership, and the admin controls workspace access.

Group name sync is not proactive

Renaming a group in your identity provider doesn't immediately update the group name in Azure Databricks. The group name syncs only when an account admin opens the group's detail page in the account console. Until then, the group retains its previous name in Azure Databricks.

Automatic identity management doesn't remove SCIM-synced memberships

Automatic identity management doesn't remove group memberships that were originally synced using SCIM provisioning. This is by design to avoid breaking existing jobs and permissions that depend on those memberships. To remove stale SCIM-synced memberships, use the [SCIM API](https://learn.microsoft.com/en-us/azure/databricks/reference/scim-2-1) to clean them up manually.

Service principal provisioning on first use

Adding a group that contains service principals to Azure Databricks doesn't provision those service principals. Azure Databricks provisions service principals only on first use, such as token authentication or job execution. Until a service principal authenticates or runs a job, it doesn't appear in Azure Databricks.

Cross-tenant Entra ID directories are not supported

Automatic identity management doesn't support cross-tenant Microsoft Entra ID directories. If you require cross-tenant identity management, configure SCIM provisioning with Microsoft Entra B2B collaboration.

Nested groups and service principals through the API and Terraform

Nested groups and service principals that aren't directly provisioned to the Azure Databricks account are visible in the account console UI but can't be retrieved or managed through the Databricks APIs or Terraform. To manage them programmatically, explicitly provision them to the account.

Permissions carry over when migrating from SCIM to automatic identity management

When you migrate from SCIM provisioning to automatic identity management, groups remain the same internal Azure Databricks objects. Unity Catalog permissions, workspace assignments, and other settings carry over automatically. You don't lose any permissions during the migration.
