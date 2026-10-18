---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_devops"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Continuous integration and delivery on Azure Databricks using Azure DevOps

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Azure DevOps to enable CI/CD for Azure Databricks projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers Azure DevOps, which is developed by a third party. To contact the provider, see [Azure DevOps Services support](https://azure.microsoft.com/support/devops).

This article guides you through configuring [Azure DevOps](https://azure.microsoft.com/products/devops/) to work with Azure Databricks. Specifically, you will configure a continuous integration and delivery (CI/CD) workflow to connect to a Git repository, run jobs using Azure Pipelines to build and unit test a Python wheel (\*.whl), and deploy it for use in Databricks notebooks.

For an overview of CI/CD with Azure Databricks, see [CI/CD on Azure Databricks](<../ci_cd_c51792/_index.md>). For best practices, see [CI/CD workflows on Databricks](<../flows/_index.md>) and [Developer best practices on Databricks](<../best_practices/_index.md>).

## Sections (read in order)

1. [About the example](<01_About_the_example.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Step 1: Add the example's files to your repository](<03_Step_1_Add_the_example_s_files_to.md>)
4. [Step 2: Define the build pipeline](<04_Step_2_Define_the_build_pipeline.md>)
5. [Step 3: Define the release pipeline](<05_Step_3_Define_the_release_pipeline.md>)
6. [Step 4: Run the build and release pipelines](<06_Step_4_Run_the_build_and_release_p.md>)
