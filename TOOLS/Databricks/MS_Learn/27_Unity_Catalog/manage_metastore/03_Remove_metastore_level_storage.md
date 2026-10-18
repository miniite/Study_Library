---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/manage_metastore/03_Remove_metastore_level_storage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Unity Catalog metastores - Remove metastore-level storage

[← Add managed storage to an existing metastore](<02_Add_managed_storage_to_an_existing.md>) · [Delete a metastore →](<04_Delete_a_metastore.md>) · section 3/4 of [Manage Unity Catalog metastores](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to update, delete, and manage the behavior of Unity Catalog metastores in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-metastore](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you have metastore-level storage for managed tables and volumes (also known as the metastore storage root), but you want to enforce data storage isolation at the catalog or schema level, you can remove the metastore-level storage option for the metastore. When you do, the following happens:

- Existing catalogs that have no storage root specified are given the metastore storage root's cloud storage location as their catalog-level managed storage location. In other words, the metastore storage root is “pushed down” to these catalogs. Access to data in these catalogs continues to function without interruption.
- Depending on how your metastore was created, there might not be an external location securable defined in Unity Catalog for the metastore storage root. In that case, a new external location and associated storage credential are created for it. The new external location is named `prior_metastore_root_location` by default.
- Every time a user creates a catalog, they must provide a dedicated storage location that is registered in Unity Catalog as an external location.

Note

If you use OpenSharing to share notebooks and you used the metastore root as shared notebook storage, you must do the following before you can remove the metastore root:

1. Remove your notebook from the share.
2. Re-add the notebook using a dedicated storage location.

See [Add notebook files to a share](<../../10_Data_sharing/create_share/_index.md>).

To remove the metastore storage root:

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click the metastore name.
4. On the **Configuration** tab, under **ADLS Gen 2 path**, click the **Remove** button.
5. On the confirmation dialog, click **Remove**.

## Add a metastore admin

Metastore admins are optional, but there are situations where you might want one for your metastore. See [Assign a metastore admin](<../admin_privileges/_index.md>).
