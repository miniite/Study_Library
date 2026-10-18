---
id: "TOOLS/Databricks/MS_Learn/23_Developers/jenkins"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD with Jenkins on Azure Databricks

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up a CI/CD pipeline on Azure Databricks using Jenkins, an open source automation server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers Jenkins, which is developed by a third party. To contact the provider, see [Jenkins Help](https://www.jenkins.io/participate/help).

This article describes how to use the [Jenkins](https://jenkins.io/) automation server with Azure Databricks to implement a CI/CD development workflow.

For an overview of CI/CD with Azure Databricks, see [CI/CD on Azure Databricks](<../ci_cd_c51792/_index.md>). For best practices, see [CI/CD workflows on Databricks](<../flows/_index.md>) and [Developer best practices on Databricks](<../best_practices/_index.md>).

## Sections (read in order)

1. [Local development machine setup](<01_Local_development_machine_setup.md>)
2. [Design the Jenkins Pipeline](<02_Design_the_Jenkins_Pipeline.md>)
3. [Validate the Databricks Asset Bundle](<03_Validate_the_Databricks_Asset_Bund.md>)
4. [Deploy the bundle to your workspace](<04_Deploy_the_bundle_to_your_workspac.md>)
5. [Test the Python wheel's component logic](<05_Test_the_Python_wheel_s_component.md>)
6. [Use the built Python wheel](<06_Use_the_built_Python_wheel.md>)
7. [Evaluate notebook job run results](<07_Evaluate_notebook_job_run_results.md>)
8. [Import and report test results](<08_Import_and_report_test_results.md>)
