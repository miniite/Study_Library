---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/manage_metastore/04_Delete_a_metastore"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Unity Catalog metastores - Delete a metastore

[← Remove metastore-level storage](<03_Remove_metastore_level_storage.md>) · [overview ↑](<_index.md>) · section 4/4 of [Manage Unity Catalog metastores](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to update, delete, and manage the behavior of Unity Catalog metastores in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-metastore](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you are closing your Azure Databricks account or have another reason to delete access to data managed by your Unity Catalog metastore, you can delete the metastore.

Warning

All objects managed by the metastore will become inaccessible using Azure Databricks workspaces. This action cannot be undone.

[Managed table](<../../21_Tables/managed/_index.md>) data and metadata will be auto-deleted after 30 days. External table data in your cloud storage is not affected by metastore deletion.

To delete a metastore:

1. As a metastore admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click the metastore name.
4. On the **Configuration** tab, click the three-button menu at the far upper right and select **Delete**.
5. On the confirmation dialog, enter the name of the metastore and click **Delete**.
