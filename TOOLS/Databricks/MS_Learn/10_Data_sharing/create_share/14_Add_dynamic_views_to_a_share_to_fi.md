---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/14_Add_dynamic_views_to_a_share_to_fi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add dynamic views to a share to filter rows and columns

[← Add views to a share](<13_Add_views_to_a_share.md>) · [Add materialized views to a share →](<15_Add_materialized_views_to_a_share.md>) · section 14/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use dynamic views to configure fine-grained access control to table data, including:

- Security at the level of columns or rows.
- Data masking.

When you create a dynamic view that uses the [CURRENT\_RECIPIENT() function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/current_recipient), you can limit recipient access according to properties that you specify in the recipient definition.

This section provides examples of restricting recipient access to table data at both the row and column level using a dynamic view.

### Requirements

- Check that you meet the [requirements](<01_Requirements.md#requirements>) for adding a view to a share.
- **Databricks Runtime version**: The `CURRENT_RECIPIENT` function is supported in Databricks Runtime 14.2 and above.

### Limitations

- All limitations for [view sharing](#views) apply.
- When a provider shares a view that uses the `CURRENT_RECIPIENT` function, the provider can't query the view directly because of the sharing context. To test such a dynamic view, the provider must share the view with themselves and query the view as a recipient.
- Providers cannot create a view that references a dynamic view.

### Set a recipient property

In these examples, the table to be shared has a column named `country`, and only recipients with a matching `country` property can view certain rows or columns.

You can set recipient properties using Catalog Explorer or SQL commands in an Azure Databricks notebook or the SQL query editor.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Recipients** tab, find the recipient you want to add the properties to and click its name.
4. On the lower‑right side of the page, under **Recipient properties**, click the ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) pencil next to **databricks.metastoreID** for a Azure Databricks recipient or next to **databricks.name** for an open recipient.
5. On the **Edit recipient properties** dialog, enter the column name as a key (in this case `country`) and the value you want to filter by as the value (for example, `CA`).
6. Click **Save**.

#### SQL

To set the property on the recipient, use `ALTER RECIPIENT`. In this example, the `country` property is set to `CA`.

```sql
ALTER RECIPIENT recipient1 SET PROPERTIES ('country' = 'CA');
```

### Create a dynamic view with row-level permission for recipients

In this example, only recipients with a matching `country` property can view certain rows.

```sql
CREATE VIEW my_catalog.default.view1 AS
  SELECT * FROM my_catalog.default.my_table
  WHERE country = CURRENT_RECIPIENT('country');
```

Another option is for the data provider to maintain a separate mapping table that maps fact table fields to recipient properties. This allows recipient properties and fact table fields to be decoupled for greater flexibility.

### Create a dynamic view with column-level permission for recipients

In this example, only recipients that match the `country` property can view certain columns. Others see the data returned as `REDACTED`:

```sql
CREATE VIEW my_catalog.default.view2 AS
  SELECT
  CASE
    WHEN CURRENT_RECIPIENT('country') = 'US' THEN pii
    ELSE 'REDACTED'
  END AS pii
  FROM my_catalog.default.my_table;
```

### Share the dynamic view with a recipient

To share the dynamic view with a recipient, use the same SQL commands or UI procedure as you would for a standard view. See [Add views to a share](#views).
