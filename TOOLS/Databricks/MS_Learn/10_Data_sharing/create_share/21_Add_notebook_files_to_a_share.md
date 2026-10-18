---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/21_Add_notebook_files_to_a_share"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add notebook files to a share

[← Add models to a share](<20_Add_models_to_a_share.md>) · [Enable sharing to external Iceberg clients →](<22_Enable_sharing_to_external_Iceberg.md>) · section 21/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 21/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Check that you meet the [requirements](<01_Requirements.md#requirements>) before adding notebook files to a share.

Use Catalog Explorer to add a notebook file to a share.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the **OpenSharing >** button.
3. On the **Shared by me** tab, find the share you want to add a notebook to and click its name.
4. Click **Manage assets** and select **Add notebook file**.
5. On the **Add notebook file** page, click the file icon to browse for the notebook you want to share.
   - Click the file you want to share and click **Select**.
   - (Optionally) specify a user-friendly alias for the file in the **Share as** field. This is the identifier that recipients see.
   - Under **Storage location**, enter the [external location](<../../06_Data_guides/cloud_storage/_index.md>) in cloud storage where you want to store the notebook. You can specify a subpath under the defined external location. If you don't specify an external location, the notebook is stored in the metastore-level storage location (or “metastore root location”). If no root location is defined for the metastore, you must enter an external location here. See [Add managed storage to an existing metastore](<../../27_Unity_Catalog/manage_metastore/_index.md>).
6. Click **Save**.

The shared notebook file now appears in the **Notebook files** list on the **Assets** tab.

### Remove notebook files from shares

To remove a notebook file from a share:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find the share that includes the notebook, and click the share name.
4. On the **Assets** tab, find the notebook file you want to remove from the share.
5. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu to the right of the row, and select **Delete notebook file**.
6. On the confirmation dialog, click **Delete**.

### Update notebook files in shares

To update a notebook that you have already shared, you must re-add it, giving it a new alias in the **Share as** field. Databricks recommends that you use a name that indicates the notebook's revised status, such as `<old-name>-update-1`. You may need to notify the recipient of the change. The recipient must select and clone the new notebook to take advantage of your update.
