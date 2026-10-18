---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/08_Add_streaming_tables_to_a_share"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add streaming tables to a share

[← Add tables and schemas secured by ABAC policies to a share](<07_Add_tables_and_schemas_secured_by.md>) · [Add managed Iceberg tables to a share →](<09_Add_managed_Iceberg_tables_to_a_sh.md>) · section 8/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Streaming tables are regular Delta tables with extra support for streaming or incremental data processing. Streaming tables are designed for append-only data sources and process each input only one time. See [Use standalone streaming tables](<../../09_Data_warehousing/streaming/_index.md>).

Check that you meet the [requirements](<01_Requirements.md#requirements>) before adding streaming tables to a share.

### Additional requirements

- If your workspace has workspace-catalog bindings enabled, check that the workspace has read and write access to the catalog the streaming table is in. For more information, see [Workspace-catalog binding](<../../27_Unity_Catalog/workspace_catalog_binding.md>).
- Shareable streaming tables must be defined on Delta tables or other shareable streaming tables or views.
- You must use a SQL warehouse or a compute on Databricks Runtime 13.3 LTS or above when you add a streaming table to a share.

### Limitations

- The streaming table cannot have row filters and column masks.
  - The base table of the streaming table can have row filters and column masks.
- The streaming table cannot have partition filters. Instead, create a view on top of the streaming table.
- Databricks-to-Open sharing recipients can only read the current snapshot of the streaming table. Time travel, query history, streaming reads, and CDF are not supported for open recipients. If your recipients need CDF, share a regular Delta table with CDF enabled.
- If the recipient doesn't have direct access to the underlying data, `LIMIT` clauses and predicate pushdown aren't supported. The system fully materializes all query results before returning them to the recipient, regardless of query filters. See [Do recipients have direct access to the underlying data in shared views, materialized views, and streaming tables?](<../opensharing/_index.md>).
- General limitations for streaming tables also apply. See [Streaming table limitations](<../../07_Data_Engineering/streaming_tables.md#streaming-table-limitations>).

### Share streaming tables with a recipient

To add streaming tables to a share:

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find the share you want to add a streaming table to and click its name.
4. Click **Manage assets > Edit assets**.
5. On the **Edit assets** page, search or browse for the streaming table that you want to share and select it.
6. (Optional) In the **Alias** column, click ![Speech bubble plus icon.](<../../_media/speechbubbleplusicon_77e838_a12ba1.svg>) to specify an alias, or alternate streaming table name, to make the streaming table name more readable. The alias is the name that the recipient sees and must use in queries. Recipients cannot use the actual streaming table name if an alias is specified.
7. Click **Save**.

#### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
ALTER SHARE <share_name> ADD TABLE <st_name> [COMMENT <comment>] [AS <shared_st_name>];
```

#### CLI

Run the following Databricks CLI command.

```bash
databricks shares update <share-name> \
  --json '{
    “updates”: [
      {
        “action”: “ADD”,
        “data_object”: {
          “name”: “<st-full-name>",
          “data_object_type”: “TABLE”,
          “comment”: “<comment>”
        }
      }
    ]
  }'
```

For information about removing streaming tables from a share, see [Update shares](<../manage_share/_index.md>).
