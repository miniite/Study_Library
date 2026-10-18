---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/default"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/catalogs/default"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage the default catalog

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/catalogs/default)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the default Unity Catalog catalog, how to decide which catalog to use as the default, and how to change it.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/catalogs/default](https://learn.microsoft.com/en-us/azure/databricks/catalogs/default); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article introduces the default Unity Catalog catalog, explains how to decide which catalog to use as the default, and shows how to change it.

## What is the default catalog in Unity Catalog?

A default catalog is configured for each workspace that is enabled for Unity Catalog. The default catalog lets you perform data operations without specifying a catalog. If you omit the top-level catalog name when you perform data operations, the default catalog is assumed.

A workspace admin can view or switch the default catalog using the Admin Settings UI. You can also set the default catalog for a cluster using a Spark config.

The workspace default catalog setting applies only when using compute that meets the [compute requirements](<../18_Compute/configure/_index.md>) for Unity Catalog. Specifically, this means that you're using either a [SQL warehouse](<../18_Compute/sql_warehouse.md>), or a cluster configured with standard or dedicated [access mode](<../18_Compute/configure/_index.md>). Compute resources that aren't compatible with Unity Catalog use `hive_metastore` as the default catalog.

Commands that do not specify the catalog (for example `GRANT CREATE TABLE ON SCHEMA myschema TO mygroup`) are evaluated for the catalog in the following order:

1. Is the catalog set for the session using a `USE CATALOG` statement or a JDBC setting?
2. Is the Spark configuration `spark.databricks.sql.initial.catalog.namespace` set on the cluster?
3. Is there a workspace default catalog set for the cluster?

Important

The pipeline configuration for Lakeflow pipelines sets a default catalog that overrides the workspace default.

## The default catalog configuration when Unity Catalog is enabled

The default catalog that was initially configured for your workspace depends on how your workspace was enabled for Unity Catalog:

- For some workspaces that were enabled for Unity Catalog automatically, the *workspace catalog* was set as the default catalog. See [Get started with Unity Catalog](<../27_Unity_Catalog/get_started.md>).
- For all other workspaces, the `hive_metastore` catalog was set as the default catalog.

When you are migrating from the Hive metastore to Unity Catalog, you can set the default catalog to `hive_metastore` to avoid impacting existing code that references the Hive metastore.

## Change the default catalog

A workspace admin can change the default catalog for the workspace. Anyone with permission to create or edit a compute resource can set a different default catalog for the compute resource.

Warning

Changing the default catalog can break existing data operations that depend on it.

To configure a different default catalog for a workspace:

1. Log in to your workspace as a workspace admin.
2. Click your username in the top bar of the workspace and select **Admin Settings** from the dropdown.
3. Click the **Advanced** tab.
4. On the **Default catalog for the workspace** row, enter the catalog name and click **Save**.

Restart your SQL warehouses and clusters for the change to take effect. All new and restarted SQL warehouses and clusters will use this catalog as the workspace default.

You can also override the default catalog for a specific cluster by setting the following Spark configuration on the cluster. This approach is not available for SQL warehouses:

```
spark.databricks.sql.initial.catalog.namespace
```

For instructions, see [Spark configuration](<../18_Compute/configure/10_Advanced_settings.md#spark-configuration>).

### View the current default catalog

To get the current default catalog for your workspace, you can use a SQL statement in a notebook or SQL Editor query. A workspace admin can get the default catalog using the Admin Settings UI.

#### Admin Settings

1. Log in to your workspace as a workspace admin.
2. Click your username in the top bar of the workspace and select **Admin Settings** from the dropdown.
3. Click the **Advanced** tab.
4. On the **Default catalog for the workspace** row, view the catalog name.

#### SQL

Run the following command in a notebook or SQL Editor query that is running on a SQL warehouse or Unity Catalog-compliant cluster. The workspace default catalog is returned as long as no `USE CATALOG` statement or JDBC setting has been set on the session, and as long as no `spark.databricks.sql.initial.catalog.namespace` config is set for the cluster.

```sql
SELECT current_catalog();
```

## Delete the workspace catalog

For workspaces with Unity Catalog enabled by default, the workspace catalog is retained even after you delete the workspace. This preserves your data. If you want to completely remove the workspace catalog and all associated data, you can use force deletion methods when deleting the workspace. For details, see [Force delete the workspace catalog](<../25_Administration/delete_workspace.md#force-delete-the-workspace-catalog>).
