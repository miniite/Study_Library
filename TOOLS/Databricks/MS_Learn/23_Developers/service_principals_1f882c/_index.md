---
id: "TOOLS/Databricks/MS_Learn/23_Developers/service_principals_1f882c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Provision a service principal by using Terraform

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/service-principals)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Terraform to provision service principals for Azure Databricks automation scenarios.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/service-principals](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

To provision a Microsoft Entra ID managed service principal by using the Azure portal and the Azure Databricks user interface instead, see [Service principals](<../../25_Administration/service_principals.md>).

Microsoft Entra ID managed service principals differ from managed identities for Azure resources, which Azure Databricks also supports for authentication. To learn how to use managed identities for Azure resources instead of Microsoft Entra ID managed service principals for Azure Databricks authentication, see [Use Azure managed identities with Azure Databricks](<../azure_mi_auth/_index.md>).

A [service principal](<../../25_Administration/service_principals.md>) is an identity for automated tools and systems like scripts, apps, and CI/CD platforms. Databricks recommends using a service principal and its OAuth token or personal access token instead of your Azure Databricks user account and personal access token. Benefits include:

- Granting and restricting access to resources independently of a user.
- Enabling users to better protect their own access tokens.
- Disabling or deleting a service principal without affecting other users.
- Removing a user when they leave the organization without impacting any service principal.

Follow these instructions to use Terraform to create a Microsoft Entra ID managed service principal in Azure, use the [Databricks Terraform provider](<../terraform/_index.md>) to link the Microsoft Entra ID service principal to your Azure Databricks workspace, and then optionally create a Microsoft Entra ID token or Azure Databricks OAuth token for the service principal.

## Sections (read in order)

1. [Requirements + Step 1: Create the service principal](<01_Requirements_Step_1_Create_the_ser.md>)
2. [Step 2: Add the service principal to the Azure Databricks workspace](<02_Step_2_Add_the_service_principal_t.md>)
3. [(Optional) Step 3: Create a Microsoft Entra ID access token for a Microsoft Entra ID service principal](<03_Optional_Step_3_Create_a_Microsoft.md>)
