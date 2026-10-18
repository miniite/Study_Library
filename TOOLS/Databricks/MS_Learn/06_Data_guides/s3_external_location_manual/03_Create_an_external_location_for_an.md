---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/s3_external_location_manual/03_Create_an_external_location_for_an"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/s3/s3-external-location-manual"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to an AWS S3 external location (read-only) - Create an external location for an AWS S3 bucket

[← Create a storage credential that accesses an AWS S3 bucket](<02_Create_a_storage_credential_that_a.md>) · [overview ↑](<_index.md>) · section 3/3 of [Connect to an AWS S3 external location (read-only)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to use Catalog Explorer or SQL to connect to an AWS S3 external location from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/s3/s3-external-location-manual](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/s3/s3-external-location-manual); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to create an external location using either Catalog Explorer or SQL. It assumes that you already have a storage credential that allows access to the S3 bucket.

### Option 1: Create an external location using Catalog Explorer

Use Catalog Explorer to manually create an external location if you prefer working within the UI. To create external locations programmatically, use [SQL](#sql).

To create the external location:

1. Log in to a workspace that is attached to the metastore.
2. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click **Connect** > **External Locations**.
4. Click **Create external location**.
5. On the **Create a new external location** dialog, click **Manual**, then **Next**.
6. In the **Create a new external location manually** dialog, enter an **External location name**.
7. Under **Storage type**, select **S3**.
8. Under **URL**, enter the S3 bucket path. For example, `s3://<bucket-path>`.
9. Under **Storage credential**, select the storage credential that grants access to the external location.

   Note

   If you don't have a storage credential object, but you do have an AWS IAM role that allows access to the S3 bucket, you can select **+ Create new storage credential** to create the storage credential object within this dialog.
10. (Optional) If you want users to have read-only access to the external location, click **Advanced Options** and select **Limit to read-only use**. You can change this setting later. For more information, see [Mark an external location as read-only](<../manage_external_locations/_index.md>).
11. (Optional) If the external location is intended for legacy workload migration, click **Advanced options** and enable **Fallback mode**.

    See [Enable fallback mode on external locations](<../hms_federation_internal/_index.md>).
12. (Optional) If the S3 bucket requires SSE encryption, you can configure an encryption algorithm to allow external tables and volumes in Unity Catalog to access data in your S3 bucket.

    For instructions, see [Configure an encryption algorithm on an external location (AWS S3 only)](<../manage_external_locations/_index.md>).
13. (Optional) File events are enabled by default to simplify setup and improve performance and capacity for features such as file arrival triggers and Auto Loader file notifications. Validation might fail if credentials aren't configured correctly. For details on setting up the credentials, see  [Set up file events for an external location](<../manage_external_locations/_index.md>). If you don't plan to use file-event features, you can still choose to force-create the location.

    To change the file event type, click **Advanced Options** and select an option from the **File event type** drop-down list:

    - **Automatic (Recommended)**: The storage queue and event subscription are automatically created and managed throughout their lifecycle.
    - **Provided**: The storage queue is provided by your organization. Choose this option if your organization requires owning and configuring the cloud resources and safety controls.
14. Click **Create**.

    During creation, you might see 'Failed - File Events Resource Provision' or 'Failed - File Events Resource Teardown' errors. These errors are expected, and don't impact read-only external location creation.
15. (Optional) Bind the external location to specific workspaces.

    By default, any privileged user can use the external location on any workspace attached to the metastore. If you want to allow access only from specific workspaces, go to the **Workspaces** tab and assign workspaces. See [Assign an external location to specific workspaces](<../manage_external_locations/_index.md>).
16. Go to the **Permissions** tab to grant permission to use the external location.

    For anyone to use the external location you must grant permissions:

    - To use the external location to add a managed storage location to metastore, catalog, or schema, grant the `CREATE MANAGED LOCATION` privilege.
    - To create external tables or volumes, grant `CREATE EXTERNAL TABLE` or `CREATE EXTERNAL VOLUME`.
    1. Click **Grant**.
    2. On the **Grant on `<external location>`** dialog, select users, groups, or service principals in **Principals** field, and select the privilege you want to grant.
    3. Click **Grant**.

### Option 2: Create an external location using SQL

To create an external location using SQL, run the following command in a notebook or the SQL query editor. Replace the placeholder values.

- `<location-name>`: A name for the external location. If `location_name` includes special characters, such as hyphens (`-`), it must be surrounded by backticks (`` ` ` ``). See [Names](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-names).
- `<bucket-path>`: The path in your cloud tenant that this external location grants access to. For example, `s3://mybucket`.
- `<storage-credential-name>`: The name of the storage credential that authorizes reading from and writing to the bucket. If the storage credential name includes special characters, such as hyphens (`-`), it must be surrounded by backticks (`` ` ` ``).

```sql
CREATE EXTERNAL LOCATION [IF NOT EXISTS] `<location-name>`
URL '<bucket-path>'
WITH ([STORAGE] CREDENTIAL `<storage-credential-name>`)
[COMMENT '<comment-string>'];
```

If you want to limit external location access to specific workspaces in your account, also known as workspace binding or external location isolation, see [Assign an external location to specific workspaces](<../manage_external_locations/_index.md>).

## Next steps

- Grant other users permission to use external locations. See [Manage external locations](<../manage_external_locations/_index.md>).
- Define managed storage locations using external locations. See [Specify a managed storage location in Unity Catalog](<../managed_storage.md>).
- Define external tables using external locations. See [Work with external tables](<../../21_Tables/external.md>).
- Define external volumes using external locations. See [What are Unity Catalog volumes?](<../volumes/_index.md>).
