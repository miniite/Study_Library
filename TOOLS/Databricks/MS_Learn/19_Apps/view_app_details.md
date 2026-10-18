---
id: "TOOLS/Databricks/MS_Learn/19_Apps/view_app_details"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/view-app-details"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View the details for a Databricks app

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/view-app-details)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to access detailed information about your app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/view-app-details](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/view-app-details); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The app details page provides comprehensive information about your Databricks app, including deployment status, runtime logs, environment configuration, and deployment history. Use this page to monitor your app's health, troubleshoot issues, and manage its configuration.

## Access the app details page

To view the details page for a Databricks app:

1. In your Databricks workspace, click the ![App icon.](<../_media/appicon_0c97af_b070cd.svg>) app switcher and select **Databricks Apps**.
2. In the **Name** column, click the app name.
3. The **Overview** tab displays details for the app, including its status, deployment location, and any associated resources.
   - To manage authorization for the app, go to the **Authorization** tab. See [Configure authorization in a Databricks app](<auth/_index.md>).
   - To access the app's deployment history, go to the **Deployments** tab. See [Deploy a Databricks app](<deploy/_index.md>).
   - To view the logs for the app, go to the **Logs** tab. See [Logging and Monitoring for Databricks Apps](<monitor/_index.md>).
   - To view the runtime environment for the app, including environment variables and installed packages, go to the **Environment** tab. See [Databricks Apps environment](<system_env.md>).
   - To view user engagement and app health metrics, go to the **Insights** tab. See [Monitor app insights](<monitor/04_Monitor_app_insights.md#monitor-app-insights>).

## Additional resources

- [Configure permissions for a Databricks app](<permissions.md>)
- [Configure a Databricks app](<configuration.md>)
- [Configure compute resources for a Databricks app](<compute_size.md>)
- [Best practices for Databricks Apps](<best_practices.md>)
