---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_share/02_View_shares_and_share_details"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage shares for OpenSharing - View shares and share details

[← Requirements](<01_Requirements.md>) · [View the recipients who have permissions on a share →](<03_View_the_recipients_who_have_permi.md>) · section 2/5 of [Manage shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Manage OpenSharing shares in Azure Databricks. View shares and share details, review recipient permissions, update share contents, and delete shares.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Check that you meet the [requirements](<../create_share/01_Requirements.md#requirements>) before viewing shares and share details.

To view a list of shares or details about a share, use Catalog Explorer, the Databricks Unity Catalog CLI, or SQL commands in an Azure Databricks notebook or the Databricks SQL query editor.

Share details include the following:

- The share's owner, creator, creation timestamp, updater, updated timestamp, comments.
- Data assets in the share.
- Recipients with access to the share.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, from the **Quick access** page, click the **OpenSharing >** button.
3. Open the **Shares** tab to view a list of shares.
4. View share details on the **Details** tab.

### SQL

To view a list of shares, run the following command in a notebook or the Databricks SQL query editor. Optionally, replace `<pattern>` with a [`LIKE` predicate](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/like).

```sql
SHOW SHARES [LIKE <pattern>];
```

To view details about a specific share, run the following command.

```sql
DESCRIBE SHARE <share-name>;
```

To view details about all tables, views, and volumes in a share, run the following command.

```sql
SHOW ALL IN SHARE <share-name>;
```

### CLI

To view a list of shares, run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

```bash
databricks shares list
```

To view details about a specific share, run the following command.

```bash
databricks shares get <share-name>
```
