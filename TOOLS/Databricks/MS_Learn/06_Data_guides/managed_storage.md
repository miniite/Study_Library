---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/managed_storage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/managed-storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Specify a managed storage location in Unity Catalog

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/managed-storage)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to associate managed storage locations with a Unity Catalog metastore, catalog, or schema and how these locations are used for managed volumes and tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/managed-storage](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/managed-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A managed storage location specifies a location in cloud object storage for storing data for managed tables and managed volumes.

You can associate a managed storage location with a metastore, catalog, or schema. Managed storage locations at lower levels in the hierarchy override storage locations defined at higher levels when managed tables or managed volumes are created.

Databricks recommends that you assign managed storage at the catalog level for logical data isolation, with metastore-level and schema-level as options.

New workspaces that are enabled for Unity Catalog automatically are created without a metastore-level managed storage location. To decide whether you need metastore-level storage, see [Get started with Unity Catalog](<../27_Unity_Catalog/get_started.md>) and [Add managed storage to an existing metastore](<../27_Unity_Catalog/manage_metastore/_index.md>).

## What is a managed storage location?

Managed storage locations have the following properties:

- Managed tables and managed volumes store data and metadata files in managed storage locations.
- Managed storage locations cannot overlap with external tables or external volumes.

The following table describes how a managed storage location is declared and associated with Unity Catalog objects:

| Associated Unity Catalog object | How to set | Relation to external locations |
| --- | --- | --- |
| Metastore | Configured by account administrator during metastore creation. | Cannot overlap an external location. |
| Standard catalog | Specified during catalog creation using the `MANAGED LOCATION` keyword, or changed after creation using `ALTER CATALOG SET MANAGED LOCATION`. | Must be contained within an external location. |
| Foreign catalog | Specified after catalog creation using Catalog Explorer. | Must be contained within an external location. |
| Schema | Specified during schema creation using the `MANAGED LOCATION` keyword, or changed after creation using `ALTER SCHEMA SET MANAGED LOCATION`. | Must be contained within an external location. |

Note

When Unity Catalog is automatically enabled for a workspace, Azure Databricks creates a workspace catalog with a managed storage location. All workspace users can create managed tables and volumes in the `default` schema of the workspace catalog. For more information about workspace catalogs, see [Get started with Unity Catalog](<../27_Unity_Catalog/get_started.md>).

The managed storage location that stores data and metadata for managed tables and managed volumes uses the following rules:

- If the containing schema has a managed location, the data is stored in the schema managed location.
- If the containing schema does not have a managed location but the catalog has a managed location, the data is stored in the catalog managed location.
- If neither the containing schema nor the containing catalog have a managed location, data is stored in the metastore managed location.

Unity Catalog prevents overlap of location governance. See [Path rules and access in Unity Catalog volumes](<paths.md>).

## Managed storage location, storage root, and storage location

When you specify a `MANAGED LOCATION` for a catalog or schema, the provided location is tracked as the **Storage Root** in Unity Catalog. To ensure that all managed entities have a unique location, Unity Catalog adds hashed subdirectories to the specified location, using the following format:

| Object | Path |
| --- | --- |
| Schema | `<storage-root>/__unitystorage/schemas/00000000-0000-0000-0000-000000000000` |
| Catalog | `<storage-root>/__unitystorage/catalogs/00000000-0000-0000-0000-000000000000` |

The fully qualified path for the managed storage location is tracked as the **Storage Location** in Unity Catalog.

You can specify the same managed storage location for multiple schemas and catalogs.

## Required privileges

Users who have the `CREATE MANAGED STORAGE` privilege on an external location can configure managed storage locations during catalog or schema creation.

Account admins can add an optional managed storage location at the metastore level.

Users with the `MANAGE` privilege and catalog owners can add a managed storage location to a foreign catalog.

To alter the managed storage location for a standard catalog or schema, you must be the owner of the catalog or schema or have `MANAGE` privilege on it, and have `CREATE MANAGED STORAGE` privilege on the target external location.

## Set a managed storage location for a metastore

To set a managed storage location for a metastore, see [Add managed storage to an existing metastore](<../27_Unity_Catalog/manage_metastore/_index.md>).

## Set a managed storage location for a standard catalog

Set a managed storage location for a standard catalog by using the `MANAGED LOCATION` keyword during catalog creation, as in the following example:

```sql
CREATE CATALOG <catalog-name>
MANAGED LOCATION 'abfss://<container-name>@<storage-account>.dfs.core.windows.net/<path>/<directory>';
```

The `MANAGED LOCATION` string, including the URI scheme and path. Must be 512 characters or fewer.

You can also use Catalog Explorer to set the managed storage location for a catalog. See [Create catalogs](<create_catalog/_index.md>).

## Alter the managed storage location for a standard catalog

**Applies to:** ![check marked yes](<../_media/check_b125d0_a9c719.png>) Databricks SQL ![check marked yes](<../_media/check_b125d0_a9c719.png>) Databricks Runtime 18.1 and above

To change the managed storage location for an existing catalog, use `ALTER CATALOG SET MANAGED LOCATION`.

Note

Altering the managed storage location affects only new managed tables and volumes created after the change. Existing managed objects are not moved to the new location.

```sql
ALTER CATALOG <catalog-name>
SET MANAGED LOCATION 'abfss://<container-name>@<storage-account>.dfs.core.windows.net/<path>/<directory>';
```

The `MANAGED LOCATION` string, including the URI scheme and path. Must be 512 characters or fewer.

## Set a managed storage location for a foreign catalog

You can set a managed storage location for a foreign catalog using Catalog Explorer.

1. Log in to a workspace that is linked to the metastore.
2. Click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. In the **Catalog** pane, find the catalog and click its name.
4. Under **Storage location**, click **Add storage location**.
5. In **Select external location**, select an external location or create a new one and specify the path.
6. Click **Save**.

## Set a managed storage location for a schema

Set a managed storage location for a schema by using the `MANAGED LOCATION` keyword during schema creation, as in the following example:

```sql
CREATE SCHEMA <catalog>.<schema-name>
MANAGED LOCATION 'abfss://<container-name>@<storage-account>.dfs.core.windows.net/<path>/<directory>';
```

The `MANAGED LOCATION` string, including the URI scheme and path. Must be 512 characters or fewer.

You can also use Catalog Explorer to set the managed storage location for a schema. See [Create schemas](<create_schema.md>).

## Alter the managed storage location for a schema

**Applies to:** ![check marked yes](<../_media/check_b125d0_a9c719.png>) Databricks SQL ![check marked yes](<../_media/check_b125d0_a9c719.png>) Databricks Runtime 18.1 and above

To change the managed storage location for an existing schema, use `ALTER SCHEMA SET MANAGED LOCATION`.

Note

Altering the managed storage location affects only new managed tables and volumes created after the change. Existing managed objects are not moved to the new location.

```sql
ALTER SCHEMA <catalog>.<schema-name>
SET MANAGED LOCATION 'abfss://<container-name>@<storage-account>.dfs.core.windows.net/<path>/<directory>';
```

The `MANAGED LOCATION` string, including the URI scheme and path. Must be 512 characters or fewer.

## Next steps

Unity Catalog uses managed storage locations automatically when you create managed tables and managed volumes. See [Unity Catalog managed tables for Delta Lake and Apache Iceberg](<../21_Tables/managed/_index.md>) and [What are Unity Catalog volumes?](<volumes/_index.md>).
