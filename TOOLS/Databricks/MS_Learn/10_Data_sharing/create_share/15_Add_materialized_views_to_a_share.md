---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/15_Add_materialized_views_to_a_share"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add materialized views to a share

[← Add dynamic views to a share to filter rows and columns](<14_Add_dynamic_views_to_a_share_to_fi.md>) · [Add metric views to a share →](<16_Add_metric_views_to_a_share.md>) · section 15/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Like views, materialized views are the results of a query, and you can access them like you would a table. Unlike regular views, the results of a materialized view reflect the state of data when the materialized view was last refreshed. For more details about materialized views, see [Use standalone materialized views](<../../09_Data_warehousing/materialized/_index.md>).

Check that you meet the [requirements](<01_Requirements.md#requirements>) before adding materialized views to a share.

### Additional requirements

- If your workspace has workspace-catalog bindings enabled, check that the workspace has read and write access to the catalog containing the materialized view. For more information, see [Workspace-catalog binding](<../../27_Unity_Catalog/workspace_catalog_binding.md>).
- Shareable materialized views must be defined on Delta tables or other shareable streaming tables, views, or materialized views.
- You must use a SQL warehouse or a compute on Databricks Runtime 13.3 LTS or above when you add a materialized view to a share.

### Limitations

- The materialized view cannot have row filters, but the base table of the materialized view can have row filters and column masks.
- The materialized view cannot have partition filters. Instead, create a view on top of the materialized view.
- Databricks-to-Open sharing recipients can only read the current snapshot of the materialized view. Streaming reads are not supported for open recipients.
- If the recipient doesn't have direct access to the underlying data, `LIMIT` clauses and predicate pushdown aren't supported. The system fully materializes all query results before returning them to the recipient, regardless of query filters. See [Do recipients have direct access to the underlying data in shared views, materialized views, and streaming tables?](<../opensharing/_index.md>).
- General limitations for materialized views also apply. See [Materialized view limitations](<../../07_Data_Engineering/materialized_views.md#limitations>).

### Share materialized views with a recipient

This section describes how to add materialized views to a share using Catalog Explorer, Databricks CLI, or SQL commands in an Azure Databricks notebook or the Databricks SQL query editor. If you prefer to use the REST API, see [PATCH /api/2.1/unity-catalog/shares/](https://docs.databricks.com/api/workspace/shares/update) in the REST API reference.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find the share you want to add a materialized view to and click its name.
4. Click **Manage assets > Edit assets**.
5. On the **Edit assets** page, search or browse for the materialized view that you want to share and select it.
6. (Optional) In the **Alias** column, click ![Speech bubble plus icon.](<../../_media/speechbubbleplusicon_77e838_a12ba1.svg>) to specify an alias, or alternate materialized view name, to make the materialized view name more readable. The alias is the name that the recipient sees and must use in queries. Recipients cannot use the actual materialized view name if an alias is specified.
7. Click **Save**.

#### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
ALTER SHARE <share_name> ADD MATERIALIZED VIEW <mv_name> [COMMENT <comment>] [AS <shared_mv_name>];
```

#### CLI

```bash
databricks shares update <share-name> \
  --json '{
    “updates”: [
      {
        “action”: “ADD”,
        “data_object”: {
          “name”: “<mat-view-full-name>”,
          “data_object_type”: “MATERIALIZED_VIEW”,
          “comment”: “<comment>”
        }
      }
    ]
  }'
```

For information about removing materialized views from a share, see [Update shares](<../manage_share/_index.md>).
