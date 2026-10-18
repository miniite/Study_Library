---
id: "TOOLS/Databricks/MS_Learn/25_Administration/migrate_to_aim/06_Disable_automatic_identity_managem"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to automatic identity management with Microsoft Entra ID - Disable automatic identity management

[← Validate automatic identity management](<05_Validate_automatic_identity_manage.md>) · [Disable SCIM provisioning →](<07_Disable_SCIM_provisioning.md>) · section 6/8 of [Migrate to automatic identity management with Microsoft Entra ID](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to migrate your Databricks account from SCIM provisioning to automatic identity management with Microsoft Entra ID.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For steps to disable automatic identity management, see [Disable automatic identity management](<../automatic_identity_management/08_Disable_automatic_identity_managem.md#disable-automatic-identity-management>).

When you disable automatic identity management after migrating from SCIM:

- Identities created by automatic identity management remain in Azure Databricks but are no longer synced with Microsoft Entra ID.
- Group memberships that were synced by automatic identity management are no longer used to resolve permissions. Users who previously inherited permissions through those group memberships lose access.
- Users who authenticated to Azure Databricks while automatic identity management was active can continue to access dashboards they previously viewed, but their group memberships are not refreshed from Microsoft Entra ID.
- Users who have never accessed Azure Databricks cannot access it after automatic identity management is disabled, even if they belong to an assigned group in Microsoft Entra ID.

Databricks recommends setting up SCIM provisioning before disabling automatic identity management. See [Configure SCIM provisioning using Microsoft Entra ID (Azure Active Directory)](<../aad/_index.md>).
