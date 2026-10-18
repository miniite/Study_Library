---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/utility_commands"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/utility-commands"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage Unity Catalog volumes

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/volumes/utility-commands)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create, drop, and manage permissions and ownership for volumes on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/utility-commands](https://learn.microsoft.com/en-us/azure/databricks/volumes/utility-commands); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page contains syntax examples for creating, managing, and dropping Unity Catalog volumes.

- For instructions on uploading, managing, or working with files in volumes, see [Work with files in Unity Catalog volumes](<volume_files/_index.md>).
- For details on exploring volumes and their contents, see [Explore storage and find data files](<files.md>).
- For a general overview of volumes, see [What are Unity Catalog volumes?](<volumes/_index.md>).
- For details about managed and external volumes, see [Managed versus external volumes](<volumes/_index.md>).
- For Unity Catalog permission details, see [Privileges for Unity Catalog volumes](<privileges.md>).

## Create a volume

When you create a volume using SQL, Catalog Explorer, or other tools, a managed volume is created by default. To create an external volume, you associate the volume with an external location.

The following instructions include example syntax for creating managed volumes and optionally specifying a cloud object storage location to create an external volume.

### Catalog Explorer

To create a volume in Catalog Explorer:

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Search or browse for the schema that you want to add the volume to and select it.
3. Click **Create** > **Volume**. (You must have sufficient privileges.)
4. Enter a name for the volume.
5. Choose whether to create a managed or external volume. See [Managed versus external volumes](<volumes/_index.md>).
6. If you're creating an external volume, do the following:
   1. Choose an external location in which to create the volume.
   2. Edit the path to reflect the sub-directory where you want to create the volume.
7. Click **Create**.

### SQL

To create a managed volume, use the following syntax:

```sql
CREATE VOLUME <catalog>.<schema>.<volume-name>;
```

To create an external volume, add the `LOCATION` clause, as in the following example:

```sql
CREATE EXTERNAL VOLUME <catalog>.<schema>.<external-volume-name>
LOCATION 'abfss://<container-name>@<storage-account>.dfs.core.windows.net/<path>/<directory>';
```

Note

When you define an external volume, cloud URI access to data under the volume path is governed by the privileges granted on the volume, not the privileges granted on the external location where the volume is stored.

See [CREATE VOLUME](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-volume).

### Required permissions

You must have the following permissions to create a volume:

| Resource | Permissions required |
| --- | --- |
| Schema | `USE SCHEMA`, `CREATE VOLUME` |
| Catalog | `USE CATALOG` |

By default, managed volumes are created in the managed storage location associated with the containing schema. See [Specify a managed storage location in Unity Catalog](<managed_storage.md>).

To create an external volume, you must also have the `CREATE EXTERNAL VOLUME` privilege for the external location that manages the cloud object storage specified in your `LOCATION` clause. See [Connect to cloud object storage using Unity Catalog](<cloud_storage/_index.md>).

## Drop a volume

### Catalog Explorer

To drop a volume in Catalog Explorer:

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Search or browse for the volume that you want to drop and select it.
3. Click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) to the right of the volume name and select **Delete**.
4. Click **Delete** in the dialog that appears to confirm.

### SQL

Use the following syntax to drop a volume:

```sql
DROP VOLUME IF EXISTS <volume-name>;
```

See [DROP VOLUME](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-drop-volume).

Note

Dropping a managed volume marks the contained files for deletion, while dropping an external volume does not. See [Managed versus external volumes](<volumes/_index.md>). For details about the data lifecycle, storage billing, and recovery options, see [Object storage lifecycle in Unity Catalog](<../27_Unity_Catalog/object_storage_lifecycle/_index.md>).

### Required permissions

Users with owner privileges or the `MANAGE` privilege can drop a volume. See [Volume ownership and `MANAGE` privileges](<privileges.md#owner>).

## Rename a volume

### Catalog Explorer

To rename a volume in Catalog Explorer:

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Search or browse for the volume that you want to rename and select it.
3. Click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) to the right of the volume name and select **Rename**.
4. Enter a name for the volume.
5. Click **Save**.

### SQL

Use the following syntax to rename a volume:

```sql
ALTER VOLUME <volume-name> RENAME TO <new-volume-name>
```

See [ALTER VOLUME](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-volume).

### Required permissions

To rename a volume, you must be the owner or have `MANAGE` on the volume, `USE SCHEMA` and `CREATE VOLUME` on the parent schema, and `USE CATALOG` on the parent catalog. See [Volume ownership and `MANAGE` privileges](<privileges.md#owner>).

## Change permissions on a volume

### Catalog Explorer

To change permissions on a volume in Catalog Explorer, start by navigating to the permissions UI:

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Search or browse for the volume that you want to change permissions on and select it.
3. Click the **Permissions** tab. Granted and inherited privileges on the volume are displayed.

To grant new privileges, do the following:

1. Click **Grant**.
2. Type to search for a principal. Select the principal you wish to grant privileges to. You can select multiple principals.
3. Select the privileges you wish to grant.
4. Click **Grant**.

Note

If the principal does not have `USE CATALOG` and `USE SCHEMA` privileges on parent resources, a warning appears that additional privileges are required. If you have sufficient permissions on the parent resources to grant those privileges, a checkbox appears to also grant those privileges.

To revoke privileges, do the following:

1. Select one or more grants.
2. Click **Revoke**.
3. Click **Revoke** in the dialog that appears to confirm.

### SQL

Use `GRANT` and `REVOKE` to change permissions on a volume.

For example, the following syntax grants `READ VOLUME` on a volume:

```sql
GRANT READ VOLUME ON VOLUME <volume-name> TO <principal>
```

The following syntax revokes `WRITE VOLUME` on a volume:

```sql
REVOKE WRITE VOLUME ON VOLUME <volume-name> FROM <principal>
```

See [Manage privileges in Unity Catalog](<../27_Unity_Catalog/manage_privileges/_index.md>).

### Required permissions

Users with owner privileges or the `MANAGE` privilege can manage permissions of a volume. See [Volume ownership and `MANAGE` privileges](<privileges.md#owner>).

## Change volume owner

### Catalog Explorer

To change the owner of a volume in Catalog Explorer, do the following:

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Search or browse for the volume that you want to change ownership for and select it.
3. In the **About this volume** pane, click the ![Edit Icon](<../_media/edit_icon_f2a7d2_b3efac.png>) next to **Owner**.
4. Type to search for a principal and select it.
5. Click **Save**.

### SQL

Use the following syntax to change the owner of a volume:

```sql
ALTER VOLUME <volume-name> SET OWNER TO <principal-name>
```

See [ALTER VOLUME](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-volume).

### Required permissions

Users with owner privileges or the `MANAGE` privilege can change the owner of a volume. See [Volume ownership and `MANAGE` privileges](<privileges.md#owner>).
