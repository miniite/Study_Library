---
id: "TOOLS/Databricks/MS_Learn/19_Apps/deploy/05_Update_or_redeploy_the_app"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy a Databricks app - Update or redeploy the app

[← Post-deployment behavior](<04_Post_deployment_behavior.md>) · [Roll back to a previous version →](<06_Roll_back_to_a_previous_version.md>) · section 5/7 of [Deploy a Databricks app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Deploy a Azure Databricks app from a workspace folder or Git repository using the UI or CLI, then redeploy or roll back to a previous version.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Redeploy your app after making changes to source code or configuration. Redeploying applies your latest updates without recreating the app. You can redeploy from either the workspace or Git repository at any time.

### Redeploy from a workspace folder

To redeploy from a workspace folder:

1. Update your app files in the workspace folder.
2. Select the app and click **Deploy**.
3. If the source code path changed or you're switching from a Git source, click the arrow next to **Deploy** and select **Deploy using a different source**.

### Redeploy from a Git repository

To redeploy from a Git repository:

1. Push your changes to the Git repository.
2. In your Azure Databricks workspace, select your app and click **Deploy**. If the Git reference changed or you're switching from a workspace source, click the arrow next to **Deploy** and select **Deploy using a different source**.

To update the Git repository using the CLI or API, use the [create-update](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/apps-commands#databricks-apps-create-update) command. Removing the Git repository from the app enforces deployment from the workspace.

Important

Changing the Git repository or switching between deployment sources (Git and workspace) deletes all Git credentials for the app's service principal. Changing only the Git reference doesn't delete credentials. You must reconfigure credentials before deploying from Git again.
