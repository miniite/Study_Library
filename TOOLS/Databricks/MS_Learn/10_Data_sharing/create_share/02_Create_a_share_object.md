---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/02_Create_a_share_object"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Create a share object

[← Requirements](<01_Requirements.md>) · [Add tables to a share →](<03_Add_tables_to_a_share.md>) · section 2/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Check that you meet the [requirements](<01_Requirements.md#requirements>) before creating a share object.

To create a share, use Catalog Explorer, the Databricks Unity Catalog CLI, or the `CREATE SHARE` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, click the **Share data** button.
4. On the **Create share** page, enter the share **Name** and an optional comment.
5. Click **Save and continue**.

   You can continue to add data assets, or you can stop and come back later.
6. On the **Add data assets** tab, select the data assets you want to share.

   For detailed instructions, additional requirements, and related limitations, see:

   - [Add tables to a share](#add-tables)
   - [Add streaming tables to a share](#streaming-tables)
   - [Add managed Iceberg tables to a share](#managed-iceberg)
   - [Add foreign schemas or tables to a share](#foreign-asset)
   - [Add volumes to a share](#volumes)
   - [Add views to a share](#views)
   - [Add materialized views to a share](#materialized-views)
   - [Add metric views to a share](#metric-views)
   - [Add models to a share](#models)
7. Click **Save and continue**.
8. On the **Add notebooks** tab, select the notebooks you want to share.

   For detailed instructions, see [Add notebook files to a share](#add-remove-notebook-files).
9. Click **Save and continue**.
10. On the **Add recipients** tab, select the recipients you want to share with.

    For detailed instructions, see [Manage access to OpenSharing data shares (for providers)](<../grant_access.md>).
11. Click **Share data** to share the data with the recipients.

    If you have not created recipients yet, click **Share data**, create recipients, and grant them access later.

### SQL

Run the following command in a notebook or the Databricks SQL query editor:

```sql
CREATE SHARE [IF NOT EXISTS] <share-name>
[COMMENT "<comment>"];
```

Now you can add tables, streaming tables, volumes, views, materialized views, and models to the share.

For detailed instructions, additional requirements, and related limitations, see:

- [Add tables to a share](#add-tables)
- [Add streaming tables to a share](#streaming-tables)
- [Add managed Iceberg tables to a share](#managed-iceberg)
- [Add foreign schemas or tables to a share](#foreign-asset)
- [Add volumes to a share](#volumes)
- [Add views to a share](#views)
- [Add materialized views to a share](#materialized-views)
- [Add metric views to a share](#metric-views)
- [Add models to a share](#models)

### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

```bash
databricks shares create <share-name>
```

You can use `--comment` to add a comment or `--json` to add assets to the share. For details, see the sections that follow.

Now you can add tables, streaming tables, volumes, views, materialized views, and models to the share.

For detailed instructions, additional requirements, and related limitations, see:

- [Add tables to a share](#add-tables)
- [Add streaming tables to a share](#streaming-tables)
- [Add managed Iceberg tables to a share](#managed-iceberg)
- [Add foreign schemas or tables to a share](#foreign-asset)
- [Add volumes to a share](#volumes)
- [Add views to a share](#views)
- [Add materialized views to a share](#materialized-views)
- [Add metric views to a share](#metric-views)
- [Add models to a share](#models)
