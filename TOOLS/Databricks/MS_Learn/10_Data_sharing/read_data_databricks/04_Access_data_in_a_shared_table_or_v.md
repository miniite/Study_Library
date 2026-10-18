---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_databricks/04_Access_data_in_a_shared_table_or_v"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Databricks-to-Databricks OpenSharing (for recipients) - Access data in a shared table or volume - Create a catalog from a share

[← Access data in a shared table or volume](<03_Access_data_in_a_shared_table_or_v.md>) · [Access data in a shared table or volume - Manage permissions for the schemas, tables, and volumes in an OpenSharing catalog →](<05_Access_data_in_a_shared_table_or_v.md>) · section 4/22 of [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/22)** - Read tables, views, volumes, models, and notebooks shared with you over the Databricks-to-Databricks OpenSharing protocol, using Unity Catalog without a credential file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To make the data in a share accessible to your team, you must create a catalog from the share or mount the share to an existing shared catalog. To create a catalog from a share, you can use Catalog Explorer, the Databricks Unity Catalog CLI, or SQL commands in an Azure Databricks notebook or the Databricks SQL query editor. To mount the share to an existing shared catalog, you can use the Catalog Explorer.

**Permissions required to create a catalog**: A metastore admin, a user who has both the `CREATE CATALOG` and `USE PROVIDER` privileges for your Unity Catalog metastore, or a user who has both the `CREATE CATALOG` privilege and ownership of the provider object.

**Permissions required to mount share to an existing catalog**: A user must have the `USE PROVIDER` privilege or have ownership of the provider object, and must also either own the existing shared catalog or have the `MANAGE` privilege on the existing shared catalog.

Note

If you are creating a catalog from an [SAP BDC](<../sap_bdc.md>) share, SAP semantic metadata (table and column comments, primary keys, foreign keys, and governance tags) syncs automatically into the catalog. No additional action is required. For details, see [SAP BDC semantic metadata](<../semantic_metadata.md>).

Note

If the share includes views, you must use a catalog name that is different than the name of the catalog that contains the view in the provider's metastore.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** to open Catalog Explorer.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared with me** tab, find and select the provider.
4. Find the desired share and click **Mount to catalog** on the share row.
5. Select **Create a new catalog** or **Mount to existing catalog** to add the data asset to an existing catalog.
6. Enter a name for your new catalog or choose which existing catalog to add the share to.
7. Click **Create** or **Mount**.

Alternatively, when you open Catalog Explorer, you can click **+ > Create Catalog** in the upper right to create a shared catalog. See [Create catalogs](<../../06_Data_guides/create_catalog/_index.md>).

#### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
CREATE CATALOG [IF NOT EXISTS] <catalog-name>
USING SHARE <provider-name>.<share-name>;
```

#### CLI

```bash
databricks catalogs create <catalog-name> /
--provider-name <provider-name> /
--share-name <share-name>
```

The catalog created from a share has a catalog type of OpenSharing. You can view the type on the catalog details page in Catalog Explorer or by running the [DESCRIBE CATALOG](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-catalog) SQL command in a notebook or Databricks SQL query. All shared catalogs are listed under **Catalog > Shared** in the Catalog Explorer left pane.

An OpenSharing catalog can be managed in the same way as regular catalogs on a Unity Catalog metastore. You can view, update, and delete an OpenSharing catalog using Catalog Explorer, the Databricks CLI, and by using `SHOW CATALOGS`, `DESCRIBE CATALOG`, `ALTER CATALOG`, and `DROP CATALOG` SQL commands.

The 3-level namespace structure under an OpenSharing catalog created from a share is the same as the one under a regular catalog on Unity Catalog: `catalog.schema.table` or `catalog.schema.volume`.

Table and volume data under a shared catalog is read-only, which means you can perform read operations like:

- `DESCRIBE`, `SHOW`, and `SELECT` for tables.
- `DESCRIBE VOLUME`, `LIST <volume-path>`, `SELECT * FROM <format>.'<volume_path>'`, and `COPY INTO` for volumes.

Notebooks in a shared catalog can be previewed and cloned by any user with `USE CATALOG` on the catalog.

Models in a shared catalog can be read and loaded for inference by any user with the following privileges: `EXECUTE` privilege on the registered model, plus `USE SCHEMA` and `USE CATALOG` privileges on the schema and catalog containing the model.
