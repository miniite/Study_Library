---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/catalogs/manage-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage catalogs

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/catalogs/manage-catalog)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to view, update, and delete catalogs in Unity Catalog using Catalog Explorer or SQL commands.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/catalogs/manage-catalog](https://learn.microsoft.com/en-us/azure/databricks/catalogs/manage-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows how to view, update, and delete catalogs in Unity Catalog. A catalog contains [schemas (databases)](<create_schema.md>), and a schema contains tables, views, volumes, models, and functions.

For more information about catalogs, see [What are catalogs in Azure Databricks?](<catalogs.md>) and [Create catalogs](<create_catalog/_index.md>). To learn how to grant and revoke access to a catalog, see [Unity Catalog privileges reference](<../27_Unity_Catalog/privileges_reference/_index.md>).

To learn how to manage a *foreign catalog*, a Unity Catalog object that mirrors a database in an external data system, see [Manage and work with foreign catalogs](<foreign_catalogs.md>).

## Requirements

To view, update, or delete a catalog:

- You must have a Unity Catalog metastore [linked to the workspace](<../27_Unity_Catalog/create_metastore/_index.md>) where you perform the task.
- The cluster that you use to run a notebook to manage a catalog must use a Unity Catalog-compliant access mode. See [Access modes](<../18_Compute/configure/_index.md>).

  SQL warehouses always support Unity Catalog.

Required permissions differ by task and are provided in each section that follows.

## View catalog details

**Permission required**: Users can see metadata for all catalogs that they own or on which they have been assigned the `USE CATALOG` or `BROWSE` permission.

Note

Users with the `BROWSE` privilege on a foreign catalog might see stale metadata in Catalog Explorer or when accessing metadata via the Unity Catalog API. Metadata visibility depends on when `REFRESH` was last run for the foreign catalog.

To view information about a catalog, you can use Catalog Explorer or a SQL command.

### Catalog Explorer

1. Log in to a workspace that is linked to the metastore.
2. Click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. In the **Catalog** pane, find the catalog and click its name.

   Some details are listed at the top of the page. Others can be viewed on the **Schemas**, **Details**, **Permissions**, and **Workspaces** tabs.

### SQL

Run `SHOW CATALOGS` in a notebook or the SQL query editor to list all catalogs in a metastore or those that match a regular expression.

Run the following SQL command to get details about a catalog. Items in square brackets are optional. Replace the placeholder `<catalog-name>`.

```sql
DESCRIBE CATALOG <catalog-name>;
```

Use `CATALOG EXTENDED` to get full details.

For more information, see [DESCRIBE CATALOG](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-catalog).

## Update a catalog

To update (or alter) a catalog, you can use Catalog Explorer or a SQL command.

**Permissions required**: Permissions required to update a catalog depend on the update:

- To change the owner, you must be the owner or have `MANAGE` on the catalog.
- To rename the catalog, you must be the owner or have `MANAGE` on the catalog, and `CREATE CATALOG` on the parent metastore.
- To add or update a comment, you must be the owner or have `MANAGE` on the catalog.
- To add or update tags, you must be the owner or have `USE CATALOG` and `APPLY TAG` on the catalog.
- To grant and revoke permissions on the catalog, you must be the catalog owner, a metastore admin, or have `MANAGE` on the catalog.

`MANAGE` on a catalog doesn't require any usage privileges. See [Usage privilege requirements for `MANAGE`](<../27_Unity_Catalog/permissions_concepts/_index.md>).

### Catalog Explorer

1. Log into a workspace that is linked to the Unity Catalog metastore.
2. Click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. In the **Catalog** pane on the left, click the catalog that you want to update.
4. Use the following page elements on the catalog details page to update the catalog:
   - **Overview** tab: update the owner, add or update tags, add or update comments. See [Manage object ownership](<../27_Unity_Catalog/manage_privileges/_index.md>), [Apply tags to Unity Catalog securable objects](<tags/_index.md>), and [Add comments to data and AI assets](<comments.md>).
   - **Permissions** tab: grant and revoke privileges on the catalog. See [Manage privileges in Unity Catalog](<../27_Unity_Catalog/manage_privileges/_index.md>).
   - The ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu: **Rename** the catalog.
   - **Create schema** button: add a schema to the catalog. See [Create schemas](<create_schema.md>).

### SQL

- To change the owner, add or update tags, and manage predictive optimization on the tables in a catalog, run the `ALTER CATALOG` command in a notebook or the SQL query editor. See [ALTER CATALOG](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-catalog).
- To grant or revoke privileges, use the `GRANT` or `REVOKE` command. See [GRANT](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-grant) and [REVOKE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-revoke).
- To add schemas to the catalog, see [What are schemas in Azure Databricks?](<schemas.md>).
- To rename a catalog using SQL, you must create a new catalog and move all assets into the new catalog.

## Delete a catalog

To delete (or drop) a catalog, you can use Catalog Explorer or a SQL command.

If the catalog or any of its child objects are included in an OpenSharing share, remove them from the share before deleting the catalog. For more information, see [Cascade deletes bypass share protection](<../10_Data_sharing/opensharing/_index.md>).

After you delete a catalog, data files for managed tables and volumes are retained to allow for a 7-day recovery window. After the recovery window ends, the data files are permanently deleted (purged) within 48 hours. Files for external tables and external volumes are not deleted. For details about the data file lifecycle, storage billing, and recovery options, see [Object storage lifecycle in Unity Catalog](<../27_Unity_Catalog/object_storage_lifecycle/_index.md>).

Warning

Do not delete the `main` catalog, even if it appears to be unused. Deleting it can break existing data operations that depend on it.

**Permission required**: Catalog owner or `MANAGE` on the catalog.

### Catalog Explorer

You must delete all schemas in the catalog except `information_schema` before you can delete a catalog. This includes the auto-created `default` schema.

1. Log in to a workspace that is linked to the metastore.
2. Click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. In the **Catalog** pane, on the left, click the catalog you want to delete.
4. In the detail pane, click the kebab menu ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) to the left of the **Create database** button and select **Delete**.
5. On the **Delete catalog** dialog, click **Delete**.

### SQL

Run the following SQL command in a notebook or Databricks SQL editor. Items in square brackets are optional. Replace the placeholder `<catalog-name>`.

For parameter descriptions, see [DROP CATALOG](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-drop-catalog).

If you use `DROP CATALOG` without the `CASCADE` option, you must delete all schemas in the catalog except `information_schema` before you can delete the catalog. This includes the auto-created `default` schema.

```sql
DROP CATALOG [ IF EXISTS ] <catalog-name> [ RESTRICT | CASCADE ]
```

For example, to delete a catalog named `vaccine` and its schemas:

```sql
DROP CATALOG vaccine CASCADE
```
