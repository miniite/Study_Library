---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/09_Add_managed_Iceberg_tables_to_a_sh"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add managed Iceberg tables to a share

[← Add streaming tables to a share](<08_Add_streaming_tables_to_a_share.md>) · [Add foreign schemas or tables to a share →](<10_Add_foreign_schemas_or_tables_to_a.md>) · section 9/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Apache Iceberg is an open source table format for analytics workloads. In Azure Databricks, you can create [Iceberg tables](<../../21_Tables/iceberg/_index.md>) in Unity Catalog, known as [managed Iceberg tables](<../../21_Tables/managed/_index.md>).

Check that you meet the [requirements](<01_Requirements.md#requirements>) before adding managed Iceberg tables to a share. Iceberg table and managed Iceberg table limitations apply. See [Limitations](<../../21_Tables/iceberg/_index.md>).

To add managed Iceberg tables to a share:

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find the share you want to add a managed Iceberg table to and click its name.
4. Click **Manage assets** > **Edit assets**.
5. On the **Edit assets** page, search or browse for the managed Iceberg table that you want to share and select it.
6. (Optional) In the **Alias** column, click ![Speech bubble plus icon.](<../../_media/speechbubbleplusicon_77e838_a12ba1.svg>) to specify an alias, or alternate managed Iceberg table name, to make the name more readable. The alias is the name that the recipient sees and must use in queries. Recipients cannot use the actual managed Iceberg table name if an alias is specified.
7. Click **Save**.

### SQL

Run the following command in a notebook or the Databricks SQL query editor. Optionally, specify `<shared_iceberg_table_name>` to expose the managed Iceberg table under a different name.

```sql
ALTER SHARE <share_name> ADD TABLE <managed_iceberg_name> [COMMENT <comment>] [AS <shared_iceberg_table_name>];
```

### CLI

Run the following Databricks CLI command.

```bash
databricks shares update <share-name> \
  --json '{
    “updates”: [
      {
        “action”: “ADD”,
        “data_object”: {
          “name”: “<managed-iceberg-full-name>",
          “data_object_type”: “TABLE”,
          “comment”: “<comment>”
        }
      }
    ]
  }'
```
