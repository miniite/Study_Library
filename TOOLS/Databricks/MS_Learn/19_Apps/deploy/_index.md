---
id: "TOOLS/Databricks/MS_Learn/19_Apps/deploy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy a Databricks app

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy)

<!-- explainer:start -->
> **From Microsoft Learn** - Deploy a Azure Databricks app from a workspace folder or Git repository using the UI or CLI, then redeploy or roll back to a previous version.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you create and develop your Azure Databricks app, deploy it to make it accessible in the Azure Databricks workspace. Deployment builds your app, installs dependencies, and runs it using the configuration defined in your project files. You can deploy apps using the Azure Databricks UI or the Databricks CLI.

Note

If you create an app from a template, Azure Databricks deploys it automatically when you first create it. However, you can still re-deploy it later after you make changes. See [Create a Databricks app from a template](<../create_app_template.md>).

## Sections (read in order)

1. [Deployment logic](<01_Deployment_logic.md>)
2. [Prepare for deployment](<02_Prepare_for_deployment.md>)
3. [Deploy the app](<03_Deploy_the_app.md>)
4. [Post-deployment behavior](<04_Post_deployment_behavior.md>)
5. [Update or redeploy the app](<05_Update_or_redeploy_the_app.md>)
6. [Roll back to a previous version](<06_Roll_back_to_a_previous_version.md>)
7. [Troubleshoot deployment issues](<07_Troubleshoot_deployment_issues.md>)
