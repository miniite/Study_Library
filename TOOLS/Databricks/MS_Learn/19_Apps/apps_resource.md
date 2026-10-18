---
id: "TOOLS/Databricks/MS_Learn/19_Apps/apps_resource"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/apps-resource"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add a Databricks app resource to a Databricks app

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/apps-resource)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to add another Databricks app as a resource for your Databricks app, enabling app-to-app communication.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/apps-resource](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/apps-resource); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add another [Databricks app](<databricks_apps.md>) as a resource for your app so it can communicate with other deployed apps. This enables app-to-app interactions, such as calling another app's API or orchestrating workflows across multiple apps.

## Add a Databricks app resource

Before you add an app as a resource, review the [app resource prerequisites](<resources.md#resources-prereqs>).

1. In the **App resources** section when you create or edit an app, click **+ Add resource** > **Databricks app**.
2. Choose the target app from the available apps in your workspace.
3. Select the [permission level](<permissions.md#permission-levels>) for your app:
   - **Can use:** Grants the app permission to call and invoke the target app. Corresponds to the `CAN USE` privilege.
4. (Optional) Specify a custom resource key, which is how you reference the target app in your app configuration. The default key is `app`.

When you add a Databricks app resource:

- Azure Databricks grants your app's [service principal](<auth/01_App_authorization.md#app-authorization>) the `CAN USE` permission on the target app.
- Your app can invoke or call the target app's endpoints.

## Environment variables

When you deploy an app with an app resource, Azure Databricks exposes the target app's name (not its URL) through environment variables that you can reference using the `valueFrom` field. To get the target app's URL, resolve the name using the Azure Databricks SDK.

**Example configuration:**

```yaml
env:
  - name: MY_OTHER_APP
    valueFrom: app # Use your custom resource key if different
```

To resolve the target app's URL in your application:

```python
import os
from databricks.sdk import WorkspaceClient

# Access the target app name from the environment variable
w = WorkspaceClient()
other_app = w.apps.get(name=os.environ["MY_OTHER_APP"])

# Get the target app's URL
url = other_app.url  # e.g. "https://my-other-app-12345.cloud.databricksapps.com"
```

For more information, see [Use environment variables to access resources](<environment_variables.md#access-resources>).

## Remove a Databricks app resource

When you remove an app resource, Databricks removes the `CAN USE` permission from the target app's permission set. Your app can no longer call or invoke the target app. The target app itself remains unchanged and continues to be available for other users and applications that have appropriate permissions.

## Best practices

Consider the following when you work with Databricks app resources:

- Use environment variables and the Azure Databricks SDK to resolve the target app's URL at runtime instead of hardcoding URLs, which keeps your app portable across environments.
- Implement error handling for cases where the target app is unavailable or returns errors.
- Monitor the health and availability of target apps, especially if your app depends on them for critical functionality.
