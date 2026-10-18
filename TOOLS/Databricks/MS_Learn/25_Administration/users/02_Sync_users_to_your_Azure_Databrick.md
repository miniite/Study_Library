---
id: "TOOLS/Databricks/MS_Learn/25_Administration/users/02_Sync_users_to_your_Azure_Databrick"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage users - Sync users to your Azure Databricks account from your Microsoft Entra ID tenant

[← Who can manage users?](<01_Who_can_manage_users.md>) · [Add users to your account →](<03_Add_users_to_your_account.md>) · section 2/7 of [Manage users](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to manage users in Azure Databricks workspaces as an account admin or workspace admin. You can add, update, or remove users.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can sync users from your Microsoft Entra ID tenant to your Azure Databricks account automatically or a SCIM provisioning connector.

**Automatic identity management** enables you to add users, service principals, and groups from Microsoft Entra ID into Azure Databricks without configuring an application in Microsoft Entra ID. Databricks uses Microsoft Entra ID as the source of record, so any changes to users or group memberships are respected in Azure Databricks. Automatic identity management is enabled by default for accounts created after August 1, 2025. For details, see [Automatic identity management](<../automatic_identity_management/_index.md>).

**SCIM provisioning** enables you to configure an enterprise application in Microsoft Entra ID to keep users and groups in sync with Microsoft Entra ID. For instructions, see [Sync users and groups from Microsoft Entra ID using SCIM](<../scim.md>).
