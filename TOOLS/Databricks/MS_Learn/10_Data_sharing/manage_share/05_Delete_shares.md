---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_share/05_Delete_shares"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage shares for OpenSharing - Delete shares

[← Update shares](<04_Update_shares.md>) · [overview ↑](<_index.md>) · section 5/5 of [Manage shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Manage OpenSharing shares in Azure Databricks. View shares and share details, review recipient permissions, update share contents, and delete shares.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you delete a share, recipients can no longer access the shared data. Check that you meet the [requirements](<../create_share/01_Requirements.md#requirements>) before deleting a share object.

To delete a share, use Catalog Explorer, the Databricks Unity Catalog CLI, or the `DELETE SHARE` SQL command in an Azure Databricks notebook or the Databricks SQL query editor. You must be an owner of the share.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, from the **Quick access** page, click the **OpenSharing >** button.
3. On the **Shared by me** tab, find the share you want to delete and click its name.
4. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu and select **Delete**.
5. On the confirmation dialog, click **Delete**.

### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
DROP SHARE [IF EXISTS] <share-name>;
```

### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

```bash
databricks shares delete <share-name>
```
