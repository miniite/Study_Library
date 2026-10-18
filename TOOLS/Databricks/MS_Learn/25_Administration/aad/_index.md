---
id: "TOOLS/Databricks/MS_Learn/25_Administration/aad"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure SCIM provisioning using Microsoft Entra ID (Azure Active Directory)

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to provision users to Azure Databricks using Microsoft Microsoft Entra ID.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to set up provisioning to the Azure Databricks account using Microsoft Entra ID.

You can also sync users and groups from Microsoft Entra ID using automatic identity management. Automatic identity management does not require you to configure an application in Microsoft Entra ID. It also supports syncing Microsoft Entra ID service principals and nested groups to Azure Databricks, which is not supported using SCIM provisioning. For more information, see [Automatic identity management](<../automatic_identity_management/_index.md>).

Automatic identity management is enabled by default for accounts created after August 1, 2025. To migrate from SCIM to automatic identity management, see [Migrate to automatic identity management with Microsoft Entra ID](<../migrate_to_aim/_index.md>).

Note

- The Microsoft Entra ID SCIM provisioning connector is not available in Azure China regions.
- SCIM provisioning is separate from configuring authentication for Azure Databricks. Authentication is handled automatically by Microsoft Entra ID, using the OpenID Connect protocol flow.

## Sections (read in order)

1. [Provision identities to your Azure Databricks account using Microsoft Entra ID](<01_Provision_identities_to_your_Azure.md>)
2. [Provisioning tips](<02_Provisioning_tips.md>)
3. [(Optional) Automate SCIM provisioning using Microsoft Graph](<03_Optional_Automate_SCIM_provisionin.md>)
4. [Troubleshooting](<04_Troubleshooting.md>)
