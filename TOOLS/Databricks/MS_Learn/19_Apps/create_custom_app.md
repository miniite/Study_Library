---
id: "TOOLS/Databricks/MS_Learn/19_Apps/create_custom_app"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/create-custom-app"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a custom Databricks app

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/create-custom-app)

<!-- explainer:start -->
> **From Microsoft Learn** - Create a custom Databricks app using your own code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/create-custom-app](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/create-custom-app); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a custom Databricks app using your own code. Start by naming the app, then upload your code and artifacts to the workspace. Azure Databricks creates the app but leaves deployment up to you, so you have full control over the app’s setup and configuration.

## Create the app

To create a custom app in the Azure Databricks UI, do the following:

1. In your Databricks workspace, click the ![App icon.](<../_media/appicon_0c97af_b070cd.svg>) app switcher and select **Databricks Apps**.
2. Click **+ Create app**.
3. Click **Create a custom app**.
4. Enter a name for your app and an optional description.

   Note

   - App names must be unique within the workspace and can only contain lowercase letters, numbers, and hyphens.
   - Don't include sensitive information in app names.
   - You can't change the app name after you create it.
   - App names and deployment history are visible to all workspace users.
5. Click **Next: Configure Git** to configure a Git repository for your app. See [Deploy from a Git repository](<deploy/_index.md>).
6. Click **Next: Configure** (or **Create app** to skip advanced configuration).

   Configure the following optional settings:

   - **App resources:** Add resources that the app service principal will access on behalf of the app. See [Add resources to a Databricks app](<resources.md>).
   - **User authorization:** Add API scopes so the app can access resources on behalf of the user. See [Configure authorization in a Databricks app](<auth/_index.md>).
   - **App Telemetry (Beta):** Configure a Unity Catalog catalog and schema to collect traces, logs, and metrics for your app. See [Configure telemetry for Databricks Apps](<observability/_index.md>).
   - **Compute:** Configure the CPU and memory for your app. See [Configure compute resources for a Databricks app](<compute_size.md>).
7. Click **Create app**.

Azure Databricks creates the app but doesn't deploy it automatically. Because you’re using custom code, you must upload your code and artifacts and then deploy the app manually.

The app details page shows the following:

- The status of app creation.
- Instructions for syncing code and artifacts from your local environment to the Azure Databricks workspace, and how to deploy the app.

Azure Databricks generates the app URL automatically based on your app name and workspace ID. You can't change the URL after you create the app. If you need a different URL, create a new app with a different name. For more information, see [App URL](<key_concepts/01_App.md#app-url>).

To learn how to update app code, see [Develop Databricks apps](<app_development.md>).
