---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/16_Add_metric_views_to_a_share"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add metric views to a share

[← Add materialized views to a share](<15_Add_materialized_views_to_a_share.md>) · [Add volumes to a share →](<17_Add_volumes_to_a_share.md>) · section 16/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Metric views define business metrics one time by separating measures from the dimensions used to group, filter, and aggregate them. For more details about metric views, see [Unity Catalog metric views](<../../27_Unity_Catalog/metric_views.md>).

Check that you meet the [requirements](<01_Requirements.md#requirements>) before adding metric views to a share.

### Limitations

- You can only share metric views with a Azure Databricks recipient.
- A metric view definition can only use a subset of Azure Databricks built-in functions and operators, the same subset supported for shared views. See [Functions supported in Databricks-to-Databricks view sharing](https://learn.microsoft.com/en-us/azure/databricks/opensharing/shared-view-functions-data-databricks).
- You cannot share a metric view that references tables with row filters or column masks.
- You cannot share a metric view that references tables governed by [ABAC policies](<../../27_Unity_Catalog/abac.md>).
- You cannot share a metric view that references tables with [catalog commits](<../../21_Tables/catalog_commits.md>) enabled. To share the metric view, drop the `catalogManaged` table feature from the source tables. See [Drop a Delta Lake table feature and downgrade table protocol](<../../21_Tables/drop_feature.md>).

If a metric view that references tables with row filters, column masks, or ABAC policies is shared anyway, recipients are blocked from querying it.

### Share metric views with a recipient

This section describes how to add metric views to a share using Catalog Explorer, Databricks CLI, or SQL commands in an Azure Databricks notebook or the Databricks SQL query editor. If you prefer to use the Unity Catalog REST API, see [PATCH /api/2.1/unity-catalog/shares/](https://docs.databricks.com/api/workspace/shares/update) in the REST API reference.

In SQL, the Databricks CLI, and Python, a metric view uses the `VIEW` data type.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. In the **Catalog** pane, at the top, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find the share you want to add a metric view to and click its name.
4. Click **Manage assets > Add data assets**.
5. On the **Add tables** page, search or browse for the metric view that you want to share and select it.
6. (Optional) Click ![Speech bubble plus icon.](<../../_media/speechbubbleplusicon_77e838_a12ba1.svg>) under the **Alias** column to specify an alternate name, or **Alias**, to make the metric view name more readable. The alias is the name that the recipient sees and must use in queries. Recipients cannot use the actual metric view name if an alias is specified.
7. Click **Save**.

#### SQL

Because a metric view uses the `VIEW` data type, run the following command in a notebook or the Databricks SQL query editor:

```sql
ALTER SHARE <share-name> ADD VIEW <catalog-name>.<schema-name>.<metric-view-name>
   [COMMENT "<comment>"]
   [AS <alias>];
```

Options include:

- `AS <alias>`: An alternate name, or alias, to make the metric view name more readable. The alias is the name that the recipient sees and must use in queries. Recipients cannot use the actual metric view name if an alias is specified. Use the format `<schema-name>.<metric-view-name>`.
- `COMMENT "<comment>"`: Comments appear in the Catalog Explorer UI and when you list and display metric view details using SQL statements.

For more information about `ALTER SHARE` options, see [ALTER SHARE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-share).

#### CLI

Because a metric view uses the `VIEW` data type, run the following Databricks CLI command:

```bash
databricks shares update <share-name> \
  --json '{
    "updates": [
      {
        "action": "ADD",
        "data_object": {
          "name": "<metric-view-full-name>",
          "data_object_type": "VIEW",
          "shared_as": "<metric-view-alias>"
        }
      }
    ]
  }'
```

`"shared_as": "<metric-view-alias>"` is optional and provides an alternate name, or alias, to make the metric view name more readable. The alias is the name that the recipient sees and must use in queries. Recipients cannot use the actual metric view name if an alias is specified. Use the format `<schema-name>.<metric-view-name>`.

To learn about additional parameters, run `databricks shares update --help` or see [PATCH /api/2.1/unity-catalog/shares/](https://docs.databricks.com/api/workspace/shares/update) in the REST API reference.

For information about removing metric views from a share, see [Update shares](<../manage_share/_index.md>).
