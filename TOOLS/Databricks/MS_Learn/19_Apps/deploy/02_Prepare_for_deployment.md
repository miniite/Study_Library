---
id: "TOOLS/Databricks/MS_Learn/19_Apps/deploy/02_Prepare_for_deployment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy a Databricks app - Prepare for deployment

[← Deployment logic](<01_Deployment_logic.md>) · [Deploy the app →](<03_Deploy_the_app.md>) · section 2/7 of [Deploy a Databricks app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Deploy a Azure Databricks app from a workspace folder or Git repository using the UI or CLI, then redeploy or roll back to a previous version.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you deploy your app, verify that your project includes the necessary components:

- **Main script** - Your entry point file, such as `app.py` or `app.js`.
- **Optional `app.yaml` file** - If your app requires a custom command or environment variables, include an `app.yaml` file to configure execution. See [Configure Databricks app execution with `app.yaml`](<../app_runtime.md>).
- **Dependencies** - Make sure all dependencies are available. See [Manage dependencies for a Databricks app](<../dependencies/_index.md>).
- **Secrets or environment values** - If you use the `env` section in `app.yaml`, verify that the referenced secrets or external sources are correctly configured and accessible. See [Add resources to a Databricks app](<../resources.md>).

In addition, make sure the app [service principal](<../../25_Administration/service_principals.md>) has access to the source code folder.

## Choose a deployment source

You can deploy Databricks apps from the following sources:

- **Workspace folder** - Upload app files to a workspace folder and deploy from there. This is the standard deployment method. See [Deploy from a workspace folder](#deploy-workspace).
- **Git repository** - Configure a Git repository for an app and deploy directly without uploading files to the workspace. The app reads code from the configured Git reference (branch, tag, or commit) each time you deploy. See [Deploy from a Git repository](#deploy-git).

You can switch between workspace and Git sources for the same app at any time. See [Update or redeploy the app](#update-redeploy).
