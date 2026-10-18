---
id: "TOOLS/Databricks/MS_Learn/25_Administration/manage_groups/01_Sync_groups_to_your_Azure_Databric"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage groups - Sync groups to your Azure Databricks account from your Microsoft Entra ID tenant

[← overview](<_index.md>) · [Add groups to your account →](<02_Add_groups_to_your_account.md>) · section 1/10 of [Manage groups](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Learn how admins create and manage Azure Databricks groups. Groups make it easier to assign access to workspaces, data, and other securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can sync groups from your Microsoft Entra ID tenant to your Azure Databricks account automatically or using a SCIM provisioning connector.

**Automatic identity management** enables you to add users, service principals, and groups from Microsoft Entra ID into Azure Databricks without configuring an application in Microsoft Entra ID. Databricks uses Microsoft Entra ID as the source of record, so any changes to users or group memberships are respected in Azure Databricks. Automatic identity management supports nested groups. Automatic identity management is enabled by default for accounts created after August 1, 2025. For details, see [Automatic identity management](<../automatic_identity_management/_index.md>).

**SCIM provisioning** enables you to configure an enterprise application in Microsoft Entra ID to keep users and groups in sync with Microsoft Entra ID. SCIM provisioning does not support nested groups. For instructions, see [Sync users and groups from Microsoft Entra ID using SCIM](<../scim.md>).
