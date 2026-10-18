---
id: "TOOLS/Databricks/MS_Learn/23_Developers/ci_cd_c51792/02_Available_tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD on Azure Databricks - Available tools

[← High-level flow](<01_High_level_flow.md>) · [Other tools for source control →](<03_Other_tools_for_source_control.md>) · section 2/3 of [CI/CD on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to use continuous integration and continuous delivery (CI/CD) systems with Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following tools support CI/CD core principles: version all files and unify asset management, define infrastructure as code, isolate environments, automate testing, and monitor and automate rollbacks.

| Area | Use these tools when you want to… |
| --- | --- |
| [Declarative Automation Bundles](#bundles) | Programmatically define, deploy, and run Databricks resources, including Lakeflow Jobs, Lakeflow pipelines, and MLOps Stacks using CI/CD best practices and flows. |
| [Databricks Terraform provider](<../terraform/_index.md>) | Provision and manage Databricks workspaces and infrastructure using [Terraform](https://www.terraform.io/). For details on when to use the Databricks Terraform provider instead of Declarative Automation Bundles, see [Developer tools use cases](<../dev_tools.md>). |
| [Continuous integration and delivery on Azure Databricks using Azure DevOps](<../azure_devops/_index.md>) | Develop a CI/CD pipeline for Azure Databricks that uses Azure DevOps. |
| [Authenticate with Azure DevOps on Azure Databricks](<../auth_with_azure_devops.md>) | Authenticate with Azure DevOps. |
| [GitHub Actions](<../github/_index.md>) | Include a GitHub Action developed for Azure Databricks in your CI/CD flow. |
| [Git webhooks for app auto-deploy](<../../19_Apps/deploy/_index.md>) | Automatically redeploy a Databricks app when you push to its configured Git branch. Azure Databricks registers a webhook (a service hook on Azure DevOps) on the repository, so pushes deploy without a CI/CD workflow. |
| [CI/CD with Jenkins on Azure Databricks](<../jenkins/_index.md>) | Develop a CI/CD pipeline for Azure Databricks that uses Jenkins. |
| [Orchestrate Lakeflow Jobs with Apache Airflow](<../../07_Data_Engineering/use_airflow_with_jobs/_index.md>) | Manage and schedule a data pipeline that uses Apache Airflow. |
| [Service principals for CI/CD](<../service_principals/_index.md>) | Use service principals, instead of users, with CI/CD. |
| [Authenticate access to Azure Databricks using OAuth token federation](<../oauth_federation.md>) | Use workload identity federation for CI/CD authentication, which eliminates the need for Databricks secrets, making it the most secure way to authenticate to Databricks. |

### Declarative Automation Bundles

[Declarative Automation Bundles](<../bundles_ac2b9f.md>) are the recommended approach to CI/CD on Databricks. Use Declarative Automation Bundles to describe Databricks resources such as jobs and pipelines as source files, and bundle them together with other assets to provide an end-to-end definition of a deployable project. These bundles of files can be source controlled, and you can use external CI/CD automation such as Github Actions to trigger deployments.

Bundles includes many features such as custom templates for enforcing consistency and best practices across your organization, and comprehensive support for deploying the code files and configuration for many Databricks resources. Authoring a bundle requires some knowledge of [bundle configuration syntax](<../settings_e2ab5f/_index.md>).

For recommendations on how to use bundles in CI/CD, see [CI/CD workflows on Databricks](<../flows/_index.md>) and [Developer best practices on Databricks](<../best_practices/_index.md>).
