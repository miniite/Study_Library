---
id: "TOOLS/Databricks/MS_Learn/25_Administration/aad/03_Optional_Automate_SCIM_provisionin"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure SCIM provisioning using Microsoft Entra ID (Azure Active Directory) - (Optional) Automate SCIM provisioning using Microsoft Graph

[← Provisioning tips](<02_Provisioning_tips.md>) · [Troubleshooting →](<04_Troubleshooting.md>) · section 3/4 of [Configure SCIM provisioning using Microsoft Entra ID (Azure Active Directory)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to provision users to Azure Databricks using Microsoft Microsoft Entra ID.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Microsoft Graph](https://learn.microsoft.com/en-us/graph/auth/auth-concepts) includes authentication and authorization libraries that you can integrate into your application to automate provisioning of users and groups to your Azure Databricks account or workspaces, instead of configuring a SCIM provisioning connector application.

1. Follow the [instructions for registering an application with Microsoft Graph](https://learn.microsoft.com/en-us/graph/auth-register-app-v2). Make a note of the **Application ID** and the **Tenant ID** for the application
2. Go to the applications's Overview page. On that page:
   1. Configure a client secret for the application, and make a note of the secret.
   2. Grant the application these permissions:
      - `Application.ReadWrite.All`
      - `Application.ReadWrite.OwnedBy`
3. Ask a Microsoft Entra ID administrator to [grant admin consent](https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/grant-admin-consent).
4. Update your application's code to [add support for Microsoft Graph](https://learn.microsoft.com/en-us/graph/migrate-azure-ad-graph-planning-checklist).
