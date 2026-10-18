---
id: "TOOLS/Databricks/MS_Learn/19_Apps/functions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/functions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add a user-defined function (UDF) resource to a Databricks app

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/functions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to add user-defined functions (UDFs) as Databricks Apps resources to execute registered SQL and Python functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/functions](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add [user-defined functions (UDFs)](<../23_Developers/unity_catalog/_index.md>) registered in Unity Catalog as Databricks Apps resources to enable your app to execute registered SQL and Python functions. UDFs provide reusable business logic, data transformations, and custom operations that can be shared across your organization with centralized governance.

## Privilege requirements

To run a UDF, the app's service principal must have the `USE CATALOG` privilege on the parent catalog, the `USE SCHEMA` privilege on the parent schema, and the `EXECUTE` privilege on the function. When you add the UDF resource, Azure Databricks automatically grants these privileges to the app's service principal.

For this automatic granting to succeed, one of the following must be true for each privilege:

- **For `USE CATALOG`:** Either all account users have the `USE CATALOG` privilege on the catalog, or you have the `MANAGE` privilege on the catalog.
- **For `USE SCHEMA`:** Either all account users have the `USE SCHEMA` privilege on the schema, or you have the `MANAGE` privilege on the schema.
- **For `EXECUTE`:** Either all account users have the `EXECUTE` privilege on the function, or you have the `MANAGE` privilege on the function.

See [Unity Catalog privileges reference](<../27_Unity_Catalog/privileges_reference/_index.md>).

## Add a user-defined function (UDF) resource

Before you add a UDF as a resource, review the [app resource prerequisites](<resources.md#resources-prereqs>).

1. In the **App resources** section when you create or edit an app, click **+ Add resource** > **UC function**.
2. Choose a UDF from the available functions in your workspace. The function must already be registered in Unity Catalog.
3. Select the permission level for your app:
   - **Can execute:** Grants the app permission to execute the UDF with the provided parameters. Corresponds to the `EXECUTE` privilege.
4. (Optional) Specify a custom resource key, which is how you reference the UDF in your app configuration. The default key is `function`.

## Environment variables

When you deploy an app with a UDF resource, Azure Databricks exposes the full three-level name through environment variables that you can reference using the `valueFrom` field.

**Example configuration:**

```yaml
env:
  - name: UC_FUNCTION_NAME
    valueFrom: function # Use your custom resource key if different
```

**Using the function in your application:**

```python
import os
from databricks.sdk import WorkspaceClient

# Access the function name
function_name = os.getenv("UC_FUNCTION_NAME")

# Initialize workspace client
w = WorkspaceClient()

# Execute the function via SQL
result = w.statement_execution.execute_statement(
    warehouse_id="your_warehouse_id",
    statement=f"SELECT {function_name}('parameter_value')"
)

# Process the result
print(f"Function result: {result}")
```

For more information, see [Use environment variables to access resources](<environment_variables.md#access-resources>).

## Remove a user-defined function (UDF) resource

When you remove a UDF resource from an app, the app's service principal loses access to the function. The UDF itself remains unchanged and continues to be available for other users and applications that have appropriate permissions.

## Best practices

Consider the following when you work with UDF resources:

- Make sure UDFs are well-documented with clear parameter descriptions and return types.
- Handle UDF errors gracefully in your app code, including parameter validation and exception handling.
- Test UDF behavior in the app context before deployment to verify expected results.
- Consider UDF dependencies on underlying tables or data sources when planning app permissions.
