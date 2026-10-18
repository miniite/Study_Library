---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/12_Add_foreign_Delta_tables_to_a_shar"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add foreign Delta tables to a share

[← Add foreign Iceberg tables to a share](<11_Add_foreign_Iceberg_tables_to_a_sh.md>) · [Add views to a share →](<13_Add_views_to_a_share.md>) · section 12/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Foreign Delta tables are foreign tables in Delta Lake format that Azure Databricks reads directly from source storage through catalog federation, for example, Delta tables in OneLake, a Hive metastore, or AWS Glue. To learn more, see [Work with foreign tables](<../../21_Tables/foreign.md>) and [What is catalog federation?](<../../06_Data_guides/catalog_federation.md>).

For Azure Databricks recipients, foreign Delta tables are always shared with full history and without a partition filter, so recipients always read the source Delta files directly using [cloud tokens](#cloud-token-eligibility). For Databricks-to-Open sharing recipients, the data is materialized on your side and delivered through pre-signed URLs.

Note

This is different from [foreign table](#foreign-asset) sharing, which shares query federation tables from sources such as PostgreSQL or MySQL.

Before you begin, check that you meet the general [requirements](#requirements) and [create a share](#create-a-share-object).

### Add a foreign Delta table to a share

To add a foreign Delta table to a share:

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find the share you want to add a foreign Delta table to and click its name.
4. Click **Manage assets** > **Edit assets**.
5. On the **Edit assets** page, search or browse for the foreign Delta table that you want to share and select it.
6. (Optional) In the **Alias** column, click ![Speech bubble plus icon.](<../../_media/speechbubbleplusicon_77e838_a12ba1.svg>) to specify an alias. The alias is the name that the recipient sees and must use in queries.
7. Click **Save**.

#### SQL

Run the following command in a notebook or the Databricks SQL query editor. Optionally, specify `<shared_table_name>` to expose the foreign Delta table under a different name.

```sql
ALTER SHARE <share_name> ADD TABLE <foreign_delta_table_name> [COMMENT <comment>] [AS <shared_table_name>];
```

#### CLI

Run the following Databricks CLI command.

```bash
databricks shares update <share-name> \
  --json '{
    "updates": [
      {
        "action": "ADD",
        "data_object": {
          "name": "<foreign-delta-table-full-name>",
          "data_object_type": "TABLE",
          "comment": "<comment>"
        }
      }
    ]
  }'
```
