---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_recipients/01_Grant_the_recipient_access_to_a_sh"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage data recipients for OpenSharing - Grant the recipient access to a share + View recipients

[← overview](<_index.md>) · [View recipient details →](<02_View_recipient_details.md>) · section 1/7 of [Manage data recipients for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Manage OpenSharing recipients in Azure Databricks: view recipients, grant share access, update properties, restrict access with IP lists, and delete recipients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Grant the recipient access to a share

After you've created the recipient and [created shares](<../create_share/_index.md>), you can grant the recipient access to those shares.

To grant share access to recipients, you can use Catalog Explorer, the Databricks Unity Catalog CLI, or the `GRANT ON SHARE` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

**Permissions required**: One of the following:

- Metastore admin.
- Delegated permissions or ownership on both the share and the recipient objects ((`USE SHARE` + `SET SHARE PERMISSION`) or share owner) AND (`USE RECIPIENT` or recipient owner).

For instructions, see [Manage access to OpenSharing data shares (for providers)](<../grant_access.md>).

To view a list of recipients, you can use Catalog Explorer, the Databricks Unity Catalog CLI, or the `SHOW RECIPIENTS` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

**Permissions required**: You must have the `USE RECIPIENT` privilege to view all recipients in the metastore. Other users have access only to the recipients that they own.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, click **Recipients**.

### SQL

Run the following command in a notebook or the Databricks SQL query editor. Optionally, replace `<pattern>` with a [`LIKE` predicate](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/like).

```sql
SHOW RECIPIENTS [LIKE <pattern>];
```

### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

```bash
databricks recipients list
```
