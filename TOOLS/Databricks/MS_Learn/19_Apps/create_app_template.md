---
id: "TOOLS/Databricks/MS_Learn/19_Apps/create_app_template"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/create-app-template"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Databricks app from a template

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/create-app-template)

<!-- explainer:start -->
> **From Microsoft Learn** - Create a Databricks app from a template.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/create-app-template](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/create-app-template); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a Databricks app quickly by starting from a template. The UI guides you through selecting a framework, naming your app, and configuring required resources. Once you create the app, Azure Databricks deploys it with example code and setup instructions to help you begin development locally.

## Create the app

To create an app from a template in the Azure Databricks UI, do the following:

1. In your Databricks workspace, click the ![App icon.](<../_media/appicon_0c97af_b070cd.svg>) app switcher and select **Databricks Apps**.
2. Click **+ Create app**.
3. Under **Install from a template**, click the tab for your preferred framework, and select a template from the list.
4. Configure the required resources that your app needs to function properly. See [Add resources to a Databricks app](<resources.md>).
5. (Optional) Choose a compute size for the app. See [Configure compute resources for a Databricks app](<compute_size.md>).
6. Click **Next** and review the app and user authorization settings.
7. Click **Next**.
8. Enter an app name and optional description.

   Note

   - App names must be unique within the workspace and can only contain lowercase letters, numbers, and hyphens.
   - Don't include sensitive information in app names.
   - You can't change the app name after you create it.
   - App names and deployment history are visible to all workspace users.
9. Click **Create app**.

Databricks Apps creates and deploys your app, including example code from the template and necessary configuration.

The app details page shows the following:

- The status of the app creation and deployment.
- Instructions for continuing development locally, including copying app artifacts to your environment and syncing changes back to the Azure Databricks workspace.

Azure Databricks generates the app URL automatically based on your app name and workspace ID. You can't change the URL after you create the app. If you need a different URL, create a new app with a different name. For more information, see [App URL](<key_concepts/01_App.md#app-url>).

## Copy artifacts to your local environment

To copy app artifacts from your workspace to your local development environment, use the Databricks CLI:

```bash
databricks workspace export-dir <workspace-path> <target-path>
```

Replace the following in the command:

- `<workspace-path>` with the path to the workspace files directory that contains your app code and artifacts.
- `<target-path>` with a path in your local environment to copy the files to.

To learn how to update app code, see [Develop Databricks apps](<app_development.md>).
