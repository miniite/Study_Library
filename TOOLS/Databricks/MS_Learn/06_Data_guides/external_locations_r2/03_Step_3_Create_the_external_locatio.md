---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_locations_r2/03_Step_3_Create_the_external_locatio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-r2"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to a Cloudflare R2 external location - Step 3: Create the external location

[← Step 2: Create the storage credential](<02_Step_2_Create_the_storage_credenti.md>) · [overview ↑](<_index.md>) · section 3/3 of [Connect to a Cloudflare R2 external location](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to use Unity Catalog to connect to a Cloudflare R2 external location from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-r2](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-r2); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create the external location, use Catalog Explorer if you prefer using a graphical UI, or SQL if you prefer programmatic creation.

### Option 1: Create an external location using Catalog Explorer

1. Log in to a workspace that is attached to the metastore.
2. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click the **External data >** button, go to the **External Locations** tab, and click **Create external location**.
4. On the **Create a new external location** dialog, click **Manual**, then **Next**.

   You cannot use the AWS Quickstart option to create an external location for DBFS root.
5. On the **Create a new external location manually** dialog, enter an **External location name**.
6. Under **Storage type**, select **R2**.
7. Under **URL**, enter the path. For example, `r2://my-bucket@my-account-id.r2.cloudflarestorage.com`.
8. Under **Storage credential**, select the storage credential that grants access to the external location.
9. (Optional) If you want users to have read-only access to the external location, click **Advanced Options** and select **Limit to read-only use**. You can change this setting later. For more information, see [Mark an external location as read-only](<../manage_external_locations/_index.md>).
10. (Optional) If the external location is intended for legacy workload migration, click **Advanced options** and enable **Fallback mode**.

    See [Enable fallback mode on external locations](<../hms_federation_internal/_index.md>).
11. Click **Create**.
12. (Optional) Bind the external location to specific workspaces.

    By default, any privileged user can use the external location on any workspace attached to the metastore. If you want to allow access only from specific workspaces, go to the **Workspaces** tab and assign workspaces. See [Assign an external location to specific workspaces](<../manage_external_locations/_index.md>).
13. Go to the **Permissions** tab to grant permission to use the external location.

    For anyone to use the external location you must grant permissions:

    - To use the external location to add a managed storage location to metastore, catalog, or schema, grant the `CREATE MANAGED LOCATION` privilege.
    - To create external tables or volumes, grant `CREATE EXTERNAL TABLE` or `CREATE EXTERNAL VOLUME`.
    1. Click **Grant**.
    2. On the **Grant on `<external location>`** dialog, select users, groups, or service principals in **Principals** field, and select the privilege you want to grant.
    3. Click **Grant**.

### Option 2: Create an external location using SQL

To create an external location using SQL, run the following command in a notebook or the SQL query editor. Replace the placeholder values.

- `<location-name>`: A name for the external location. If `location_name` includes special characters, such as hyphens (`-`), it must be surrounded by backticks (`` ` ` ``). See [Names](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-names).
- `<bucket-path>`: The path in your cloud tenant that this external location grants access to. For example, `r2://my-bucket@my-account-id.r2.cloudflarestorage.com`.
- `<storage-credential-name>`: The name of the storage credential that authorizes reading from and writing to the bucket. If the storage credential name includes special characters, such as hyphens (`-`), it must be surrounded by backticks (`` ` ` ``).

```sql
CREATE EXTERNAL LOCATION [IF NOT EXISTS] `<location-name>`
URL '<bucket-path>'
WITH ([STORAGE] CREDENTIAL `<storage-credential-name>`)
[COMMENT '<comment-string>'];
```

If you want to limit external location access to specific workspaces in your account, also known as workspace binding or external location isolation, see [Assign an external location to specific workspaces](<../manage_external_locations/_index.md>).
