---
id: "TOOLS/Databricks/MS_Learn/19_Apps/sql_warehouse"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/sql-warehouse"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add a SQL warehouse resource to a Databricks app

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/sql-warehouse)

<!-- explainer:start -->
> **From Microsoft Learn** - This article explains how to add a SQL warehouse as a Databricks Apps resource.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/sql-warehouse](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/sql-warehouse); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add [SQL warehouses](<../18_Compute/sql_warehouse.md>) as Databricks Apps resources to enable your app to connect to compute resources and run SQL queries.

## Add a SQL warehouse resource

Before you add a SQL warehouse as a resource, review the [app resource prerequisites](<resources.md#resources-prereqs>).

1. In the **App resources** section when you create or edit an app, click **+ Add resource** > **SQL warehouse**.
2. Choose a SQL warehouse from the available options in your workspace.
3. Select the appropriate permission level for your app:
   - **Can use:** Grants the app permission to connect to the SQL warehouse and run queries. This is the minimum required permission for most applications.
   - **Can manage:** Grants the app permission to alter configuration, scaling, and other administrative settings. Only select this if your app specifically needs to administer the warehouse.
4. (Optional) Specify a custom resource key, which is how you reference the SQL warehouse in your app configuration. The default key is `sql-warehouse`.

## Environment variables

When you deploy an app with a SQL warehouse resource, Azure Databricks exposes the warehouse ID through environment variables that you can reference using the `valueFrom` field.

For more information, see [Access environment variables from resources](<environment_variables.md#access-resources>).

## Remove a SQL warehouse resource

When you remove a SQL warehouse resource from an app, the app's service principal loses access to the warehouse. The SQL warehouse itself remains unchanged and continues to be available for other users and applications that have appropriate permissions.

## Best practices

Consider the following when you work with SQL warehouse resources:

- Grant minimal permissions. Use `Can use` permissions unless your app specifically needs to perform administrative tasks on the warehouse.
- SQL warehouses consume compute resources. Monitor your app's query patterns and warehouse utilization to optimize costs.
- Implement retry logic and error handling in your app to manage potential connection issues or warehouse unavailability.
- Select warehouse sizes that match your app's performance requirements and expected query loads.
