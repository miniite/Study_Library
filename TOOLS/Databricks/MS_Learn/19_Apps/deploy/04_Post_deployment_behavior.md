---
id: "TOOLS/Databricks/MS_Learn/19_Apps/deploy/04_Post_deployment_behavior"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy a Databricks app - Post-deployment behavior

[← Deploy the app](<03_Deploy_the_app.md>) · [Update or redeploy the app →](<05_Update_or_redeploy_the_app.md>) · section 4/7 of [Deploy a Databricks app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Deploy a Azure Databricks app from a workspace folder or Git repository using the UI or CLI, then redeploy or roll back to a previous version.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After deployment completes, Azure Databricks starts your app based on the defined `command` in your `app.yaml` file or defaults to running `python app.py`. The app overview page shows the current status and provides access to logs, deployment history, and environment information.

![View the app overview page after app deployment](<../../_media/hello_world_app_details_after_deploy_793_db557c.png>)

To view the deployed app's output, click the app link.

Go to the **Logs** tab for debugging and runtime monitoring. See [Logging and Monitoring for Databricks Apps](<../monitor/_index.md>).
