---
id: "TOOLS/Databricks/MS_Learn/23_Developers/ci_cd_c51792/01_High_level_flow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD on Azure Databricks - High-level flow

[← overview](<_index.md>) · [Available tools →](<02_Available_tools.md>) · section 1/3 of [CI/CD on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to use continuous integration and continuous delivery (CI/CD) systems with Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A common flow for an Azure Databricks CI/CD pipeline is:

1. **Version**: Store your Azure Databricks code and notebooks in a version control system like Git. This allows you to track changes over time and collaborate with other team members.
   - Individual users use a Git folder to author and test changes before committing them to a Git repository. See [CI/CD with Databricks Git folders](<../ci_cd.md>).
   - Optionally configure [bundle Git settings](<../reference_7081ff/15_Common_objects.md#git>).
2. **Code**: Develop code and unit tests in an Azure Databricks notebook in the workspace or locally using an IDE.
   - Use the [Lakeflow Pipelines Editor](<../../07_Data_Engineering/multi_file_editor/_index.md>) to develop pipelines in the workspace.
   - Use the [Databricks Visual Studio Code extension](<../vscode_ext.md>) to develop and deploy local changes to Azure Databricks workspaces.
3. **Build**: Use Declarative Automation Bundles settings to automatically build certain artifacts during deployments.
   - Configure the bundle configuration [artifacts](<../reference_7081ff/01_artifacts.md#artifacts>) mapping.
   - [Pylint](https://www.pylint.org/) extended with the [Databricks Labs pylint plugin](https://github.com/databrickslabs/pylint-plugin) helps enforce coding standards and detect bugs in your Databricks notebooks and application code.
4. **Deploy**: Deploy changes to the Azure Databricks workspace using Declarative Automation Bundles with tools like [Azure DevOps](https://learn.microsoft.com/en-us/azure/devops/user-guide/what-is-azure-devops), [GitHub Actions](https://docs.github.com/en/actions), or [Jenkins](https://www.jenkins.io/doc/book/getting-started/).
   - Configure deployments using bundle [deployment modes](<../deployment_modes.md>).
   - For details about using Azure DevOps and Databricks, see [Continuous integration and delivery on Azure Databricks using Azure DevOps](<../azure_devops/_index.md>).
   - For Databricks GitHub Actions examples, see [GitHub Actions](<../github/_index.md>).
   - To use Jenkins Pipeline with Databricks, see [CI/CD with Jenkins on Azure Databricks](<../jenkins/_index.md>).
5. **Test**: Develop and run automated tests to validate your code changes.
   - Use tools like [pytest](https://docs.pytest.org/) to test your integrations.
6. **Run**: Use the Databricks CLI with Declarative Automation Bundles to automate runs in your Azure Databricks workspaces.
   - Run bundle resources using [databricks bundle run](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#run).
7. **Monitor**: Monitor the performance of your code and production workloads in Azure Databricks using tools such as [jobs monitoring](<../../07_Data_Engineering/monitor/_index.md>). This helps you identify and resolve any issues that arise in your production environment.
