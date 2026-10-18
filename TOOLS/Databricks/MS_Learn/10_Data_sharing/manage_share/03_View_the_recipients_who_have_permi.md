---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_share/03_View_the_recipients_who_have_permi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage shares for OpenSharing - View the recipients who have permissions on a share

[← View shares and share details](<02_View_shares_and_share_details.md>) · [Update shares →](<04_Update_shares.md>) · section 3/5 of [Manage shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Manage OpenSharing shares in Azure Databricks. View shares and share details, review recipient permissions, update share contents, and delete shares.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Check that you meet the [requirements](<../create_share/01_Requirements.md#requirements>) before viewing the recipients.

To view the list of shares that a recipient has been granted access to, use Catalog Explorer, the Databricks Unity Catalog CLI, or the `SHOW GRANTS TO RECIPIENT` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, from the **Quick access** page, click the **OpenSharing >** button.
3. On the **Shared by me** tab, find and select the recipient.
4. Go to the **Recipients** tab to view the list of recipients who can access the share.

### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
SHOW GRANTS ON SHARE <share-name>;
```

### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

```bash
databricks shares share-permissions <share-name>
```
