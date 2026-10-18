---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_devops/02_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Continuous integration and delivery on Azure Databricks using Azure DevOps - Prerequisites

[← About the example](<01_About_the_example.md>) · [Step 1: Add the example's files to your repository →](<03_Step_1_Add_the_example_s_files_to.md>) · section 2/6 of [Continuous integration and delivery on Azure Databricks using Azure DevOps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to use Azure DevOps to enable CI/CD for Azure Databricks projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use this article's example, you must have:

- An existing [Azure DevOps](https://azure.microsoft.com/products/devops) project. If you do not yet have a project, [create a project in Azure DevOps](https://learn.microsoft.com/en-us/azure/devops/organizations/projects/create-project?view=azure-devops).
- An existing repository with a Git provider that Azure DevOps supports. You will add the Python example code, the example Python notebook, and related release settings files to this repository. If you do not yet have a repository, create one by following your Git provider's instructions. Then, connect your Azure DevOps project to this repository if you have not done so already. For instructions, follow the links in [Supported source repositories](https://learn.microsoft.com/en-us/azure/devops/pipelines/repos/?view=azure-devops).
- This article's example uses OAuth machine-to-machine (M2M) authentication to authenticate a Microsoft Entra ID service principal to an Azure Databricks workspace. You must have a Microsoft Entra ID service principal with an Azure Databricks OAuth secret for that service principal. See [Authorize service principal access to Azure Databricks with OAuth](<../oauth_m2m/_index.md>).

Tip

You can also authenticate Azure DevOps to Databricks using an [Azure Resource Manager service connection](<../auth_with_azure_devops.md>) or [Databricks workload identity federation](<../provider_azure_devops.md>). These options eliminate the need to manage secrets.
