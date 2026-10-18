---
id: "TOOLS/Databricks/MS_Learn/23_Developers/service_principals"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service principals for CI/CD

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/service-principals)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use service principals with CI/CD for Azure Databricks projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/service-principals](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to use service principals for CI/CD with Azure Databricks. A [service principal](<../../25_Administration/service_principals.md>) is an identity created for use with automated tools and applications, including:

- CI/CD platforms such as [GitHub Actions](https://github.com/features/actions), [Azure Pipelines](https://azure.microsoft.com/services/devops/pipelines/), and [GitLab CI/CD](https://docs.gitlab.com/ee/ci/)
- [Airflow](<../../07_Data_Engineering/use_airflow_with_jobs/_index.md>) in data pipelines
- [Jenkins](<../jenkins/_index.md>)

As a security best practice, Databricks recommends using a service principal and its token instead of your Azure Databricks user or your Databricks personal access token for your workspace user to give CI/CD platforms access to Azure Databricks resources. Some benefits to this approach include the following:

- You can grant and restrict access to Azure Databricks resources for a service principal independently of a user. For instance, this allows you to prohibit a service principal from acting as an admin in your Azure Databricks workspace while still allowing other specific users in your workspace to continue to act as admins.
- Users can safeguard their access tokens from being accessed by CI/CD platforms.
- You can temporarily disable or permanently delete a service principal without impacting other users. For instance, this allows you to pause or remove access from a service principal that you suspect is being used in a malicious way.
- If a user leaves your organization, you can remove that user without impacting any service principal.

To give a CI/CD platform access to your Azure Databricks workspace, do the following:

Choose one of the following supported MS Entra authentication mechanisms with a service connection:

- Microsoft Entra workload identity federation, using the Azure CLI as the authentication mechanism.

  - A Microsoft Entra service principal, using a Microsoft Entra client secret as the authentication mechanism.
    - A Microsoft Entra ID managed identity.

  For details on implementating authentication with Microsoft Entra, see [Authenticate with Azure DevOps on Azure Databricks](<../auth_with_azure_devops.md>).

  To learn how to specifically authenticate access to Azure Databricks Git folders using Azure DevOps, see [Authorize a Microsoft Entra service principal to access Git folders](<../automate_with_ms_entra.md>).

## Sections (read in order)

1. [Requirements + Set up GitHub Actions](<01_Requirements_Set_up_GitHub_Actions.md>)
2. [Set up Azure Pipelines](<02_Set_up_Azure_Pipelines.md>)
3. [Set up GitLab CI/CD](<03_Set_up_GitLab_CI_CD.md>)
