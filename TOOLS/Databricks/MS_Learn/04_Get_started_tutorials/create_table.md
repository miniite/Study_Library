---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/create_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/create-table"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create your first table and grant privileges

**Learn page** · `get-started` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/getting-started/create-table)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create a table and assign permissions in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/create-table](https://learn.microsoft.com/en-us/azure/databricks/getting-started/create-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial provides a quick walkthrough of creating a table and granting privileges in Azure Databricks using the Unity Catalog data governance model. As of November 9, 2023, workspaces in new accounts are automatically enabled for Unity Catalog and include the permissions required for all users to complete this tutorial.

If you are unsure if your workspace is enabled for Unity Catalog, see [Get started with Unity Catalog](<../27_Unity_Catalog/get_started.md>). If you would like to familiarize yourself with Unity Catalog data objects, see [What is Unity Catalog?](<../27_Unity_Catalog/unity_catalog.md>).

This article is intended for users but may also be of interest to admins who are newly responsible for workspace management.

## Requirements

In order to perform the tasks described in this article, you must have:

- An Azure Databricks workspace that was enabled for Unity Catalog automatically.
- Permissions to attach to a compute resource. See [Classic compute overview](<../18_Compute/use_compute.md>).

## Step 1: Create your first table

Unity Catalog includes a three-level namespace for data objects: `catalog.schema.table`. In this example, you'll run a notebook that creates a table named `department` in the workspace catalog and `default` schema (database).

Note

The workspace catalog is the default catalog created with your workspace that all users have access to. It shares a name with your workspace.

You can define access to tables declaratively using SQL or the Databricks Explorer UI:

1. In the sidebar, click **+New** > **Notebook**.
2. Select `SQL` as your notebook language.
3. Click **Connect** and attach the notebook to a compute resource.
4. Add the following commands to the notebook and run them (replace `<workspace-catalog>` with the name of your workspace catalog):

   ```sql
   USE CATALOG <workspace-catalog>
   ```

   ```sql
   CREATE TABLE IF NOT EXISTS default.department
   (
      deptcode   INT,
      deptname  STRING,
      location  STRING
   );
   ```

   ```sql
   INSERT INTO default.department VALUES
      (10, 'FINANCE', 'EDINBURGH'),
      (20, 'SOFTWARE', 'PADDINGTON');
   ```
5. In the sidebar, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog** and then search for the workspace catalog (`<workspace-name>`) and the `default` schema, where you'll find your new `department` table.

![Use Catalog Explorer to find a table in workspace catalog](<../_media/table_search_explorer_workspace_catalog_c32b8f.png>)

## Step 2: Manage permissions on your table

As the original table creator, you're the table *owner*, and you can grant other users permission to read or write to the table. You can even transfer ownership, but we won't do that here. For more information about the Unity Catalog privileges and permissions model, see [Manage privileges in Unity Catalog](<../27_Unity_Catalog/manage_privileges/_index.md>).

### Grant permissions using the UI

To give users permissions on your table using the UI:

1. Click the table name in Catalog Explorer to open the table details page, and go to the **Permissions** tab.
2. Click **Grant**.
3. On the **Grant on** dialog:
   1. Select the users and groups you want to give permission to.
   2. Select the privileges you want to grant. For this example, assign the `SELECT` (read) privilege and click **Grant**.

### Grant permissions using SQL statements

You can also grant those permissions using the following SQL statement in a Azure Databricks notebook or the SQL query editor. In this example, you give a group called `data-consumers` permissions on your table:

```sql
GRANT SELECT ON TABLE default.department TO `data-consumers`;
```

## Additional resources

Learn more about:

- [Create tables](<../21_Tables/managed/_index.md>)
- [Creating catalogs](<../06_Data_guides/create_catalog/_index.md>)
- [Creating schemas](<../06_Data_guides/create_schema.md>)
- [Creating views](<../06_Data_guides/create_views.md>)
- [Creating volumes (non-tabular data)](<../06_Data_guides/volumes/_index.md>)
- [Managing privileges](<../27_Unity_Catalog/manage_privileges/_index.md>)
- [Exploratory data analysis (EDA) techniques](<../06_Data_guides/eda_tutorial/_index.md>)
