---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_locations_dbfs_root"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-dbfs-root"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to a DBFS root external location (legacy)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-dbfs-root)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure an external location in Unity Catalog to govern access to your DBFS root storage location.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-dbfs-root](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-dbfs-root); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to connect to a [Databricks File System (DBFS) root](<dbfs_root.md>) storage external location. After you connect, you can to govern access to objects in DBFS root storage using Unity Catalog.

Although Databricks recommends against storing data in DBFS root storage, your workspace might do so because of legacy practices. For example, your workspace-local, legacy Azure Databricks Hive metastore might have stored data in the DBFS root. Follow this guide to connect to the DBFS root by first creating a [storage credential](<cloud_storage/_index.md>) object that allows access to the DBFS root, then an [external location](<cloud_storage/_index.md>) object that defines the path to the DBFS root. These objects allow you to connect to your legacy Hive metastore so that your team can work with your Hive metastore tables using Unity Catalog. See [Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore](<hms_federation_concepts/_index.md>) and [Enable Hive metastore federation for a legacy workspace Hive metastore](<hms_federation_internal/_index.md>).

## Requirements

To create an external location for the DBFS root, you must have a [storage credential](<cloud_storage/_index.md>) defined in Unity Catalog that gives access to the DBFS root’s cloud storage location. If you don't already have one, the system can create one for you during the process of creating the external location.

**Permissions requirements**:

- You must have the `CREATE STORAGE CREDENTIAL` and `CREATE EXTERNAL LOCATION` privileges on the metastore. Metastore admins have these privileges by default.

  Note

  If a storage credential for the DBFS root's storage location already exists, then the user who creates the external location does not need `CREATE STORAGE CREDENTIAL`, but does need `CREATE EXTERNAL LOCATION` on both the storage credential and the metastore.
- You must be a workspace admin to have the system create the storage credential for you during external location creation.

  You do not have to be a workspace admin if a storage credential that gives access to the DBFS root storage location already exists and you have `CREATE EXTERNAL LOCATION` on both the storage credential and the metastore.

## Create the external location

You can use Catalog Explorer to create an external location for the DBFS root.

1. In the sidebar, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click **Connect** > **External Locations**.
3. Click **Create external location**.
4. Enter an **External location name**.
5. For **Storage type**, select **DBFS Root**.

   The **URL** and subpath fields are populated with the cloud storage path to the DBFS root.

   Important

   When you create an external location for the DBFS root, you must use the subpath to the DBFS root location, not the path to the entire bucket. The URL and subpath are pre-populated with `user/hive/warehouse`, which is the default storage location for Hive metastore tables. If you want more fine-grained access control to the data in DBFS root, you can create separate external locations for sub-paths within DBFS root.

   Warning

   Your DBFS root might be stored in Azure Blob Storage instead of Azure Data Lake Storage. These locations are accessed using the `wasb` driver, which does not allow directory or file-level controls. Therefore, Unity Catalog can enforce access control only at the container level, which means that users with access to this external location can potentially access other data in the same container if they are using compute resources with dedicated access mode (formerly single user access mode). To prevent this, enforce the use of standard access mode (formerly shared access mode) compute resources, SQL warehouses, or serverless compute.
6. Select a storage credential that grants access to the DBFS root cloud storage location or, if none has been defined, click **+ Create new storage credential**.

   A storage credential is created automatically when you save the external location.
7. (Optional) Add a comment.
8. (Optional) Click **Advanced options** and enable **Fallback mode**.

   Fallback mode is intended for legacy workload migration scenarios. See [Enable fallback mode on external locations](<hms_federation_internal/_index.md>).
9. Click **Create**.
10. Go to the **Permissions** tab to grant permission to use the external location.

    1. Click **Grant**.
    2. Select users, groups, or service principals in **Principals** field, and select the privilege you want to grant.
    3. Click **Grant**.
11. (Optional) Set the workspaces that can access this external location.

    By default, users on any workspace that uses this Unity Catalog metastore can be granted access to the data in this location. You can limit that access to specific workspaces. Databricks recommends limiting access to the workspace that the DBFS root is in.

    See [Bind an external location to one or more workspaces](<manage_external_locations/_index.md>).
