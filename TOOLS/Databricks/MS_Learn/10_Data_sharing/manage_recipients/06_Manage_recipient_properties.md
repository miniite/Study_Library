---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_recipients/06_Manage_recipient_properties"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage data recipients for OpenSharing - Manage recipient properties

[← Manage email recipients](<05_Manage_email_recipients.md>) · [Delete a recipient →](<07_Delete_a_recipient.md>) · section 6/7 of [Manage data recipients for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Manage OpenSharing recipients in Azure Databricks: view recipients, grant share access, update properties, restrict access with IP lists, and delete recipients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-recipients); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Recipient objects include predefined properties that you can use to refine data sharing access. For example, you can use them to do the following:

- Share different table partitions with different recipients, enabling you to use the same shares with multiple recipients while maintaining data boundaries between them.
- Share dynamic views that limit recipient access to table data at the row or column level based on recipient properties.

You can also create custom properties.

The predefined properties start with `databricks.` and include the following:

- `databricks.accountId`: The Azure Databricks account that a data recipient belongs to (Databricks-to-Databricks sharing only).
- `databricks.metastoreId`: The Unity Catalog metastore that a data recipient belongs to (Databricks-to-Databricks sharing only).
- `databricks.name`: The name of the data recipient.

Custom properties that might be of value could include, for example, `country`. For example, if you attach the custom property `'country' = 'us'` to a recipient, you can partition table data by country and share only rows that have US data with the recipients that have that property assigned. You can also share a dynamic view that restricts row or column access based on recipient properties. For more detailed examples, see [Use recipient properties to do partition filtering](<../create_share/_index.md>) and [Add dynamic views to a share to filter rows and columns](<../create_share/_index.md>).

### Requirements

You must use a SQL warehouse or compute running Databricks Runtime 12.2 or above.

### Add properties when you create or update a recipient

You can add properties when you create a recipient or update them for an existing recipient. You can use Catalog Explorer, the Databricks Unity Catalog CLI, or SQL commands in an Azure Databricks notebook or the Databricks SQL query editor.

**Permissions required**: Metastore admin or user with the `CREATE RECIPIENT` privilege for the Unity Catalog metastore.

#### Catalog Explorer

When you [create](<../create_recipient.md#create-recipient-db-to-db>) or [update](#update) a recipient using Catalog Explorer, add or update custom properties by doing the following:

1. Go to the Recipient details page.

   If you are creating a new recipient, you land on this page after you click **Create**. If you are updating an existing recipient, go to this page by clicking the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) **gear icon > OpenSharing > Shared by me > Recipients** and selecting the recipient.
2. On the lower‑right side of the page, under **Recipient properties**, click the ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) pencil next to **databricks.metastoreID** for a Azure Databricks recipient or next to **databricks.name** for an open recipient.
3. Enter a property name (**Key**) and **Value**.

   For example, if you want to filter shared data by country and share only US data with this recipient, you can create a key named “country” with a value of “US.”
4. Click **Save**.

#### SQL

To add a custom property when you create a recipient, run the following command in a notebook or the Databricks SQL query editor:

```sql
CREATE RECIPIENT [IF NOT EXISTS] <recipient-name>
[USING ID '<sharing-identifier>'] /* Skip this if you are using open sharing */
[COMMENT "<comment>"]
PROPERTIES ( '<property-key>' = '<property-value>' [, ...] );
```

`<property-key>` can be a string literal or identifier. `<property-value>` must be a string literal.

For example:

```sql
CREATE RECIPIENT acme PROPERTIES ('country' = 'us', 'partner_id' = '001');
```

To add, edit, or delete custom properties for an existing recipient, run one of the following:

```sql
ALTER RECIPIENT <recipient-name> SET PROPERTIES ( '<property-key>' = '<property-value>' [, ...] );

ALTER RECIPIENT <recipient-name> UNSET PROPERTIES ( '<property-key>' );
```

#### CLI

To add custom properties when you create a recipient, run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/). Replace the placeholder values:

- `<recipient-name>`: The name of the recipient.
- `<property-key>` can be a string literal or identifier.
- `<property-value>` must be a string literal.

```bash
databricks recipients create \
--json='{
  "name": "<recipient-name>",
  "properties_kvpairs": {
    "properties": {
      "<property-key>": "<property-value>",
    }
  }
}'
```

For example:

```bash
databricks recipients create \
--json='{
  "name": "<recipient-name>",
  "properties_kvpairs": {
    "properties": {
      "country": "us",
      "partner_id":"001"
    }
  }
}'
```

To add or edit custom properties for an existing recipient, use `update` instead of `create`:

```bash
databricks recipients update \
--json='{
  "name": "<recipient-name>",
  "properties_kvpairs": {
    "properties": {
      "country": "us",
      "partner_id":"001"
    }
  }
}'
```

### View recipient properties

To view recipient properties, follow the instructions in [View recipient details](#recipient-details).
