---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/schemas/manage-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage schemas

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/schemas/manage-schema)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to view, update, and delete schemas (databases) registered using Unity Catalog in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/schemas/manage-schema](https://learn.microsoft.com/en-us/azure/databricks/schemas/manage-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows how to view, update, and delete schemas in Unity Catalog.

See also [What are schemas in Azure Databricks?](<schemas.md>) and [Create schemas](<create_schema.md>).

Note

In Hive metastore, you must use SQL commands to manage schemas. Behavior in legacy Hive metastore differs from Unity Catalog. Permissions required depend on whether or not you are using table access control. See [Schemas in Hive metastore](<hive_metastore/_index.md>) and [Hive metastore privileges and securable objects (legacy)](<../27_Unity_Catalog/object_privileges/_index.md>).

## Requirements

To work with schemas in Unity Catalog:

- You must have a Unity Catalog metastore [linked to the workspace](<../27_Unity_Catalog/create_metastore/_index.md>) where you perform the schema creation.
- The cluster that you use to run a notebook to manage a schema must use a Unity Catalog-compliant access mode. See [Access modes](<../18_Compute/configure/_index.md>). SQL warehouses always support Unity Catalog.
- Permissions required to alter, view, and drop schemas in Unity Catalog are listed in the sections that follow.

## Find and view schemas

In Unity Catalog, users can see all schemas on which they have been assigned the `USE SCHEMA` permission, along with the `USE CATALOG` permission on the schema's parent catalog. To access or list a table or view in a schema, users must also have `SELECT` permission on the table or view.

### Catalog Explorer

1. Log in to a workspace that is linked to the Unity Catalog metastore.
2. Click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. In the **Catalog** pane on the left, click the catalog that contains the schema (`hive_metastore` if it's in the Hive metastore).

Alternatively, you can search for the schema using the **Type to filter** field in the Catalog pane.

### SQL

Run `SHOW SCHEMAS` in a notebook or the SQL query editor to list all schemas in a catalog or those that match a regular expression. Run `DESCRIBE SCHEMA` to get details about a schema. See [SHOW SCHEMAS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-schemas) and [DESCRIBE SCHEMA](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-schema).

## Update a schema

To update (or alter) a schema in a Unity Catalog catalog, you can use Catalog Explorer or a SQL command.

**Permissions required**: Permissions required to update a schema in Unity Catalog depend on the update:

- To change the owner, you must be the owner or have `MANAGE` on the schema and `USE CATALOG` on the parent catalog.
- To rename the schema, you must be the owner or have `MANAGE` on the schema, and `USE CATALOG` and `CREATE SCHEMA` on the parent catalog.
- To add or update a comment, you must be the owner or have `MANAGE` on the schema and `USE CATALOG` on the parent catalog.
- To add or update tags, you must be the owner or have `USE SCHEMA` and `APPLY TAG` on the schema and `USE CATALOG` on the parent catalog.
- To add a table, you must be the schema owner or have `USE SCHEMA` and `CREATE TABLE` on the schema and `USE CATALOG` on the parent catalog.
- To add a volume, you must be the schema owner or have `USE SCHEMA` and `CREATE VOLUME` on the schema and `USE CATALOG` on the parent catalog.
- To grant and revoke permissions on the schema, you must be the schema owner, the owner of the parent catalog, a metastore admin, or have `MANAGE` on the schema and `USE CATALOG` on the parent catalog.

`MANAGE` on a schema doesn't require `USE SCHEMA` on that schema. See [Usage privilege requirements for `MANAGE`](<../27_Unity_Catalog/permissions_concepts/_index.md>).

### Catalog Explorer

1. Log into a workspace that is linked to the Unity Catalog metastore.
2. Click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. In the **Catalog** pane on the left, click the catalog that contains the schema and then click the schema to open the schema details page.

   Alternatively, you can search for the schema using the **Type to filter** field in the Catalog pane.
4. Use the following page elements on the schema details page to update the schema:

   - **Overview** tab: update the owner, add or update tags, add or update comments. See [Manage object ownership](<../27_Unity_Catalog/manage_privileges/_index.md>), [Apply tags to Unity Catalog securable objects](<tags/_index.md>), and [Add comments to data and AI assets](<comments.md>).
   - **Permissions** tab: grant and revoke privileges on the schema. See [Manage privileges in Unity Catalog](<../27_Unity_Catalog/manage_privileges/_index.md>).
   - The ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu: **Rename** the schema.
   - **Create** button: create a table or volume in the schema. See [Create or modify a table using file upload](https://learn.microsoft.com/en-us/azure/databricks/ingestion/create-or-modify-table) and [What are Unity Catalog volumes?](<volumes/_index.md>).

### SQL

- To change the owner, add or update tags, set schema properties, and manage predictive optimization on the tables in a schema, run the `ALTER SCHEMA` command in a notebook or the SQL query editor. See [ALTER SCHEMA](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-schema).
- To grant or revoke privileges, use the `GRANT` or `REVOKE` command. See [GRANT](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-grant) and [REVOKE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-revoke).
- To add tables, volumes, and other data and AI assets to a schema, see the documentation for creating the asset (for example [Azure Databricks tables](<../21_Tables/tables.md>) or [Manage model lifecycle in Unity Catalog](<../15_Machine_learning/manage_model_lifecycle/_index.md>)).
- To rename a schema using SQL, you must create a new schema and move all assets into the new schema.

## Delete a schema

To delete (or drop) a schema in a Unity Catalog catalog, you can use Catalog Explorer or a SQL command.

If the schema or any of its child objects are included in an OpenSharing share, remove them from the share before deleting the schema. For more information, see [Cascade deletes bypass share protection](<../10_Data_sharing/opensharing/_index.md>).

**Permissions required**: To drop a schema in Unity Catalog, you must be its owner.

### Catalog Explorer

You must delete all tables in the schema before you can delete it.

1. Log in to a workspace that is linked to the metastore.
2. Click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. In the **Catalog** pane, on the left, click the schema that you want to delete.
4. In the detail pane, click the kebab menu ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) in the upper right corner and select **Delete**.
5. On the **Delete schema** dialog, click **Delete**.

### SQL

Run the following SQL command in a notebook or the SQL query editor. Items in square brackets are optional. Replace the placeholder `<schema-name>`.

For parameter descriptions, see [DROP SCHEMA](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-drop-schema).

If you use `DROP SCHEMA` without the `CASCADE` option, you must delete all tables in the schema before you can delete it.

```sql
DROP SCHEMA [ IF EXISTS ] <schema-name> [ RESTRICT | CASCADE ]
```

For example, to delete a schema named `inventory_schema` and its tables:

```sql
DROP SCHEMA inventory_schema CASCADE
```

## Next steps

To learn how to add tables and volumes to your schema, see [Azure Databricks tables](<../21_Tables/tables.md>) and [What are Unity Catalog volumes?](<volumes/_index.md>).
