---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sqltools_driver/02_Connect_to_a_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqltools-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Driver for SQLTools for Visual Studio Code - Connect to a schema

[← Requirements](<01_Requirements.md>) · [Run an existing query →](<03_Run_an_existing_query.md>) · section 2/4 of [Databricks Driver for SQLTools for Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to use the Databricks Driver for SQLTools along with Visual Studio Code to explore SQL objects and to run SQL queries in remote Databricks SQL warehouses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqltools-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqltools-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In Visual Studio Code, on the sidebar, click the **SQLTools** icon.
2. In the **SQLTools** view, if this is your first time using the SQLTools extension, click **Add New Connection** within the **Connections** pane. Otherwise, click the **Add New Connection** icon in the pane's title bar.
3. On the **SQLTools Settings** tab, for the **Select a database driver** step, click the **Databricks** icon.
4. For the **Connection Settings** step, enter the following information about your warehouse, catalog, and schema:

   1. For **Connection name**, enter some unique name for this connection.
   2. (Optional) For **Connection group** enter the name of an existing connection group to add the new connection to that group. Or, enter a unique name to create a new connection group with the new connection. Connection groups make it easier to find connections in the extension.
   1. For **Connect using**, select one of the following:
      - To use an Azure Databricks personal access token for authentication, select **Hostname and Token**.
      - For Databricks Driver for SQLTools versions 0.4.2 and above, to use OAuth U2M or M2M or Azure CLI authentication, select **VS Code extension (beta)**.
   1. If you selected **Hostname and Token** for **Connect using**, then for **Host**, enter the warehouse's **Server hostname** setting. To get a warehouse's **Server hostname** setting, see [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
   2. For **Path**, enter the warehouse's or cluster's **HTTP path** setting. To get a warehouse's **HTTP path** setting, see [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
   3. If you selected **Hostname and Token** for **Connect using**, enter your Azure Databricks personal access token value in **Token**.
   4. For **Catalog**, enter the name of your catalog.

      Note

      For workspaces that are not enabled for Unity Catalog, you can leave **Catalog** blank to use the default value of `hive_metastore`.
   5. For **Schema**, enter the name of your schema.
   6. (Optional) For **Show records default limit**, leave the default of `50` to show only up to the first 50 rows for each query, or enter a different limit.
5. Click **Test Connection**.
6. If the connection test succeeds, click **Save Connection**.

## Change a connection's settings

This procedure assumes that you have successfully connected to at least one warehouse.

1. If the SQLTools view is not visible, then in Visual Studio Code, on the sidebar, click the **SQLTools** icon.
2. In the **Connections** pane, expand the connection group, if one exists for your target connection.
3. Right-click the connection, and click **Edit Connection**.
4. Change the target settings.
5. Click **Test Connection**.
6. If the connection test succeeds, click **Save Connection**.

## Browse a schema's objects

1. In the **Connections** pane, expand the connection group, if one exists for your target connection.
2. Double-click or expand the target connection for your warehouse.
3. Expand the target database (schema), if one exists for your connection.
4. Expand **Tables** or **Views**, if one or more tables or views exist for your database (schema).
5. Expand any target table or view to view the table's or view's columns.

## View the rows or schema for a table or view

With **Tables** or **Views** expanded in the **Connections** pane, do one of the following:

- To show the table's or view's rows, right-click the table or view, and click **Show Table Records** or **Show View Records**.
- To show the table's or view's schema, right-click the table or view, and click **Describe Table** or **Describe View**.

## Generate an insert query for a table

1. Place your cursor in an existing editor at the location where you want the insert query to be added.
2. With **Tables** expanded in the **Connections** pane, right-click the table, and click **Generate Insert Query**. The insert query's definition is added at the cursor's insertion point.

## Create and run a query

This procedure assumes that you have successfully connected to at least one warehouse.

1. In the **Connections** pane, expand the connection group, if one exists for your target connection.
2. Double-click or expand the target connection for your warehouse.
3. With the connection selected, click **New SQL File** in the **Connections** pane's title bar. A new editor tab appears.
4. Enter your SQL query in the new editor.
5. To run the SQL query, click **Run on active connection** in the editor. The query's results display in a new editor tab.
