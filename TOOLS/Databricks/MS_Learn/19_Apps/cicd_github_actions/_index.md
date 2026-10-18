---
id: "TOOLS/Databricks/MS_Learn/19_Apps/cicd_github_actions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD for Databricks Apps with GitHub Actions

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions)

<!-- explainer:start -->
> **From Microsoft Learn** - Automate Databricks Apps deployments from GitHub Actions using Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to automate the deployment of a Databricks app from GitHub using GitHub Actions and [Declarative Automation Bundles](<../../23_Developers/bundles_ac2b9f.md>). It covers workload identity federation, the workflow YAML, and a health check that confirms the app is serving the latest code after each deployment.

For generic GitHub Actions guidance for Azure Databricks jobs and pipelines, see [GitHub Actions](<../../23_Developers/github/_index.md>). For the workload identity federation setup, see [Enable workload identity federation for GitHub Actions](<../../23_Developers/provider_github.md>).

Note

To redeploy your app automatically on every push to a branch, you might not need a GitHub Actions workflow at all. Enable [automatic Git deployments](<../deploy/_index.md>) (`auto_deploy`) instead, and use the workflow on this page only when you want build, test, or approval gates before deploying.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 3. Configure your bundle for production deployments](<02_Step_3_Configure_your_bundle_for_p.md>)
3. [Step 4. Add the deploy workflow](<03_Step_4_Add_the_deploy_workflow.md>)
4. [Step 5. Wait for the app to be healthy](<04_Step_5_Wait_for_the_app_to_be_heal.md>)
