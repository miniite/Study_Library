---
id: "TOOLS/Databricks/MS_Learn/25_Administration/aad/02_Provisioning_tips"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure SCIM provisioning using Microsoft Entra ID (Azure Active Directory) - Provisioning tips

[← Provision identities to your Azure Databricks account using Microsoft Entra ID](<01_Provision_identities_to_your_Azure.md>) · [(Optional) Automate SCIM provisioning using Microsoft Graph →](<03_Optional_Automate_SCIM_provisionin.md>) · section 2/4 of [Configure SCIM provisioning using Microsoft Entra ID (Azure Active Directory)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to provision users to Azure Databricks using Microsoft Microsoft Entra ID.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Users and groups that existed in the Azure Databricks account prior to enabling provisioning exhibit the following behavior upon provisioning sync:
  - Users and groups are merged if they also exist in Microsoft Entra ID.
  - Users and groups are ignored if they don't exist in Microsoft Entra ID. Users that don't exist in Microsoft Entra ID cannot log in to Azure Databricks.
- Individually assigned user permissions that are duplicated by membership in a group remain even after the group membership is removed for the user.
- Directly removing users from an Azure Databricks account using the account console has the following effects:
  - The removed user loses access to that Azure Databricks account and all workspaces in the account.
  - The removed user will not be synced again using Microsoft Entra ID provisioning, even if they remain in the enterprise application.
- The initial Microsoft Entra ID sync is triggered immediately after you enable provisioning. Subsequent syncs are triggered every 20-40 minutes, depending on the number of users and groups in the application. See [Provisioning summary report](https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/check-status-user-account-provisioning) in the Microsoft Entra ID documentation.
- You cannot update the email address of an Azure Databricks user. If you need to update an email address, contact your Azure Databricks account team.
- You cannot sync nested groups or Microsoft Entra ID service principals from the **Azure Databricks SCIM Provisioning Connector** application. Databricks recommends using the enterprise application to sync users and groups and manage nested groups and service principals within Azure Databricks. However, you can also use the [Databricks Terraform provider](https://registry.terraform.io/providers/databricks/databricks/latest/docs) or custom scripts that target the Azure Databricks SCIM API to sync nested groups or Microsoft Entra ID service principals.
- Updates to group names in Microsoft Entra ID do not sync into Azure Databricks.
- The parameters `userName` and `emails.value` must match. A mismatch can lead to Azure Databricks rejecting user creation requests from the Microsoft Entra ID SCIM application. For cases such as external users or aliased emails, you might need to change the enterprise application's default SCIM mapping to use `userPrincipalName` rather than `mail`.
