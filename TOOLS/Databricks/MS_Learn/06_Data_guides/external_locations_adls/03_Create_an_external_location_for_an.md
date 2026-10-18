---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_locations_adls/03_Create_an_external_location_for_an"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to an Azure Data Lake Storage Gen2 (ADLS Gen2) external location - Create an external location for an ADLS Gen2 container

[← Create a storage credential that accesses ADLS Gen2](<02_Create_a_storage_credential_that_a.md>) · [Verify the connection →](<04_Verify_the_connection.md>) · section 3/4 of [Connect to an Azure Data Lake Storage Gen2 (ADLS Gen2) external location](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to use Unity Catalog to connect to an Azure Data Lake Storage Gen2 external location from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to create an external location using either Catalog Explorer or SQL. It assumes that you already have a storage credential that allows access to your ADLS Gen2 container. If you don't have a storage credential, follow the steps in [Create a storage credential that accesses ADLS Gen2](#storage-credential).

### Option 1: Create an external location manually using Catalog Explorer

You can create an external location manually using Catalog Explorer.

To create the external location:

1. Log in to a workspace that is attached to the metastore.
2. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>), then click **Create an external location**.
4. Enter an **External location name**.
5. Under **Storage type**, select **Azure**.
6. Under **URL**, enter the ADLS Gen2 container path. For example, `abfss://mycontainer@mystorageaccount.dfs.core.windows.net/<path>`.
7. Under **Storage credential**, select the storage credential that grants access to the external location.
8. (Optional) If you want users to have read-only access to the external location, click **Advanced Options** and select **Limit to read-only use**. For more information, see [Mark an external location as read-only](<../manage_external_locations/_index.md>).
9. (Optional) If the external location is intended for a Hive metastore federated catalog, click **Advanced options** and enable **Fallback mode**.

   See [Enable fallback mode on external locations](<../hms_federation_internal/_index.md>).
10. (Optional) To enable the ability to subscribe to change notifications on the external location, click **Advanced Options** and select **Enable file events**.

    For details, see  [Set up file events for an external location](<../manage_external_locations/_index.md>).
11. Click **Create**.
12. (Optional) Bind the external location to specific workspaces.

    By default, any privileged user can use the external location on any workspace attached to the metastore. If you want to allow access only from specific workspaces, go to the **Workspaces** tab and assign workspaces. See [Assign an external location to specific workspaces](<../manage_external_locations/_index.md>).
13. Go to the **Permissions** tab to grant permission to use the external location.

    For anyone to use the external location you must grant permissions:

    - To use the external location to add a managed storage location to metastore, catalog, or schema, grant the `CREATE MANAGED LOCATION` privilege.
    - To create external tables or volumes, grant `CREATE EXTERNAL TABLE` or `CREATE EXTERNAL VOLUME`.

    Follow these steps:

    1. Click **Grant**.
    2. On the **Grant on `<external location>`** dialog, select users, groups, or service principals in **Principals** field, and select the privilege you want to grant.
    3. Click **Grant**.

### Option 2: Create an external location using SQL

To create an external location using SQL, run the following command in a notebook or the SQL query editor. Replace the placeholder values. For required permissions and prerequisites, see [Requirements](#requirements).

- `<location-name>`: A name for the external location. If `location_name` includes special characters, such as hyphens (`-`), it must be surrounded by backticks (`` ` ` ``). See [Names](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-names).
- `<container-path>`: The path in your cloud tenant that this external location grants access to. For example, `abfss://mycontainer@mystorageaccount.dfs.core.windows.net/`.
- `<storage-credential-name>`: The name of the storage credential that authorizes reading from and writing to the container. If the storage credential name includes special characters, such as hyphens (`-`), it must be surrounded by backticks (`` ` ` ``).

```sql
CREATE EXTERNAL LOCATION [IF NOT EXISTS] `<location-name>`
URL '<container-path>'
WITH ([STORAGE] CREDENTIAL `<storage-credential-name>`)
[COMMENT '<comment-string>'];
```

If you want to limit external location access to specific workspaces in your account, also known as workspace binding or external location isolation, see [Assign an external location to specific workspaces](<../manage_external_locations/_index.md>).
