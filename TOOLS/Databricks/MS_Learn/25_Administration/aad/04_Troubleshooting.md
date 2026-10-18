---
id: "TOOLS/Databricks/MS_Learn/25_Administration/aad/04_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure SCIM provisioning using Microsoft Entra ID (Azure Active Directory) - Troubleshooting

[← (Optional) Automate SCIM provisioning using Microsoft Graph](<03_Optional_Automate_SCIM_provisionin.md>) · [overview ↑](<_index.md>) · section 4/4 of [Configure SCIM provisioning using Microsoft Entra ID (Azure Active Directory)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to provision users to Azure Databricks using Microsoft Microsoft Entra ID.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Users and groups do not sync

- If you are using the **Azure Databricks SCIM Provisioning Connector** application:
  - In the account console verify that the Azure Databricks SCIM token that was used to set up provisioning is still valid.
- Do not attempt to sync nested groups, which are not supported by Microsoft Entra ID automatic provisioning. For more information, see [this page](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/user-provisioning).

### Microsoft Entra ID service principals do not sync

- The **Azure Databricks SCIM Provisioning Connector** application does not support syncing service principals.

### After initial sync, the users and groups stop syncing

If you are using the **Azure Databricks SCIM Provisioning Connector** application: After the initial sync, Microsoft Entra ID does not sync immediately after you change user or group assignments. It schedules a sync with the application after a delay, based on the number of users and groups. To request an immediate sync, go to **Manage > Provisioning** for the enterprise application and select **Clear current state and restart synchronization**.

### Microsoft Entra ID provisioning service IP range not accessible

The Microsoft Entra ID provisioning service operates under specific IP ranges. If you need to restrict network access, you must allow traffic from the IP addresses for `AzureActiveDirectory` in the Azure IP Ranges and Service Tags – Public Cloud file. Download from the [Microsoft download site](https://www.microsoft.com/en-us/download/). Use the `AzureActiveDirectory` service tag, not a subtag such as `AzureActiveDirectory.ServiceEndpoint`. Subtag IP ranges do not include all SCIM provisioning traffic IPs. For more information, see [IP Ranges](https://learn.microsoft.com/en-us/azure/active-directory/app-provisioning/use-scim-to-provision-users-and-groups).
