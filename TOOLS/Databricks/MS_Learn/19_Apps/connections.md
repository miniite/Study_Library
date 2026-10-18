---
id: "TOOLS/Databricks/MS_Learn/19_Apps/connections"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connections"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add a Unity Catalog connection resource to a Databricks app

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connections)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to add Unity Catalog connections as Databricks Apps resources for secure access to external data sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connections](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connections); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add [Unity Catalog connections](<../06_Data_guides/http/_index.md>) as Databricks Apps resources to enable secure access to external services and data sources. Unity Catalog connections manage credentials and authentication details, so you don't have to hardcode credentials in your application code.

## Add a Unity Catalog connection resource

Before you add a Unity Catalog connection as a resource, review the [app resource prerequisites](<resources.md#resources-prereqs>).

1. In the **App resources** section when you create or edit an app, click **+ Add resource** > **UC connection**.
2. Choose a Unity Catalog connection from the list of available connections in your workspace.
3. Select the permission level for your app:
   - **Use Connection:** Grants the app permission to use the connection to access external services. Corresponds to the `USE CONNECTION` privilege.
4. (Optional) Specify a custom resource key, which is how you reference the connection in your app configuration. The default key is `connection`.

When you add a Unity Catalog connection resource:

- Azure Databricks grants your app's [service principal](<auth/01_App_authorization.md#app-authorization>) the `USE CONNECTION` privilege on the selected connection.
- The app can access external services without managing credentials directly.
- Connection credentials are securely managed by Unity Catalog and not exposed to your application code.

## Environment variables

When you deploy an app with a Unity Catalog connection resource, Azure Databricks exposes the connection name through environment variables that you can reference using the `valueFrom` field.

**Example configuration:**

```yaml
env:
  - name: UC_CONNECTION_NAME
    valueFrom: connection # Use your custom resource key if different
```

**Using the connection in your application:**

```python
import os
import requests
from databricks.sdk import WorkspaceClient

# Access the connection name
connection_name = os.getenv("UC_CONNECTION_NAME")

# Initialize workspace client
w = WorkspaceClient()

# Make HTTP request through the connection
response = requests.post(
    f"{w.config.host}/api/2.0/unity-catalog/connections/{connection_name}/proxy/api/v1/resource",
    headers={
        **w.config.authenticate(),
        "Content-Type": "application/json",
        "extra_header_key": "extra_header_value",
    },
    json={"key": "value"},
)

# Process the response
print(response.text)
```

For more information, see [Use environment variables to access resources](<environment_variables.md#access-resources>).

## Remove a Unity Catalog connection resource

When you remove a Unity Catalog connection resource from an app, the app's service principal loses access to the connection. The connection itself remains unchanged and continues to be available for other users and applications that have appropriate permissions.

## Best practices

Consider the following when you work with Unity Catalog connection resources:

- Implement error handling and retry logic for connection failures and network issues.
- Monitor API response times and connection latency, especially for cross-region or cross-cloud requests.
- Consider data egress costs when making requests to external services, particularly for large payloads or high-volume API calls.
- Regularly review and rotate connection credentials according to your security policies.
- Validate API responses and implement appropriate timeout values for external service calls.
