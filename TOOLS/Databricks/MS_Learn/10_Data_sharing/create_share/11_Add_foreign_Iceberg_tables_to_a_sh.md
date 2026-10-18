---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/11_Add_foreign_Iceberg_tables_to_a_sh"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add foreign Iceberg tables to a share

[← Add foreign schemas or tables to a share](<10_Add_foreign_schemas_or_tables_to_a.md>) · [Add foreign Delta tables to a share →](<12_Add_foreign_Delta_tables_to_a_shar.md>) · section 11/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Foreign Iceberg tables are tables federated from foreign Iceberg catalogs using Lakehouse Federation. To learn more about Apache Iceberg tables in Azure Databricks, see [What is Apache Iceberg in Azure Databricks?](<../../21_Tables/iceberg/_index.md>).

Before you begin, check that you meet the general [requirements](#requirements) and [create a share](#create-a-share-object). You can also share foreign Iceberg tables to recipients using external Iceberg clients. For more information, see [Enable sharing to external Iceberg clients](#iceberg-clients).

Note

To verify recipients receive the freshest data, periodically refresh your foreign Iceberg tables. Any `SELECT` query or `REFRESH TABLE` command refreshes the table metadata.

Databricks recommends setting up a scheduled job so the foreign Iceberg table on Azure Databricks stays in sync with the remote Iceberg source. For more information about scheduling refreshes, see [Schedule a query](<../../09_Data_warehousing/schedule_query.md>).

### Additional requirements

- If you are sharing foreign Iceberg tables with open recipients not using Iceberg clients, you must use [default storage](<../../25_Administration/default_storage.md>). You must enable the **OpenSharing for Default Storage – Expanded Access** feature at the account level. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).
- When sharing with open recipients not using Iceberg clients, the shared data is first filtered and materialized using your compute and storage. You might incur additional costs. For more information, see [How do I incur and check OpenSharing costs?](<../opensharing/_index.md>) and [Do recipients have direct access to the underlying data in shared views, materialized views, and streaming tables?](<../opensharing/_index.md>).
- Foreign Iceberg tables must have Iceberg reads enabled. If Iceberg reads are not enabled, the table cannot be added to a share. See [Read Delta Lake tables with Iceberg clients](<../../21_Tables/iceberg_reads/_index.md>).
  ![Foreign Iceberg table with Delta Uniform Iceberg section in details tab.](<../../_media/iceberg_delta_uniform_c14572_1088b8.png>)

### Limitations

- Partitions aren't supported.
- When sharing with open recipients not using an Iceberg client, `LIMIT` clauses and predicate pushdown aren't supported. The system fully materializes all query results before returning them to the recipient, regardless of query filters.

### Add a foreign Iceberg table to a share

Foreign Iceberg tables are automatically shared with full history.

To add a foreign Iceberg table to a share:

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find the share you want to add a foreign Iceberg table to and click its name.
4. Click **Manage assets** > **Edit assets**.
5. On the **Edit assets** page, search or browse for the foreign Iceberg table that you want to share and select it.
6. (Optional) In the **Alias** column, click ![Speech bubble plus icon.](<../../_media/speechbubbleplusicon_77e838_a12ba1.svg>) to specify an alias. The alias is the name that the recipient sees and must use in queries.
7. Click **Save**.

#### SQL

Run the following command in a notebook or the Databricks SQL query editor. Optionally, specify `<shared_table_name>` to expose the foreign Iceberg table under a different name.

```sql
ALTER SHARE <share_name> ADD TABLE <foreign_iceberg_table_name> [COMMENT <comment>] [AS <shared_table_name>];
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
          "name": "<foreign-iceberg-table-full-name>",
          "data_object_type": "TABLE",
          "comment": "<comment>"
        }
      }
    ]
  }'
```
