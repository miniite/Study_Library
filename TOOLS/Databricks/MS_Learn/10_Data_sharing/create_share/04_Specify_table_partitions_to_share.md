---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/04_Specify_table_partitions_to_share"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Specify table partitions to share

[← Add tables to a share](<03_Add_tables_to_a_share.md>) · [Add tables with deletion vectors or column mapping to a share →](<05_Add_tables_with_deletion_vectors_o.md>) · section 4/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To share only part of a table when you add the table to a share, provide a partition specification. Specify partitions when you add a table to a share or update a share, using Catalog Explorer, the Databricks Unity Catalog CLI, or SQL commands in an Azure Databricks notebook or the Databricks SQL query editor. See [Add tables to a share](#add-tables) and [Update shares](<../manage_share/_index.md>).

### Example

The following SQL example shares part of the data in the `inventory` table, partitioned by the `year`, `month`, and `date` columns:

- Data for the year 2021.
- Data for December 2020.
- Data for December 25, 2019.

```sql
ALTER SHARE share_name
ADD TABLE inventory
PARTITION (year = "2021"),
          (year = "2020", month = "Dec"),
          (year = "2019", month = "Dec", date = "2019-12-25");
```

### Use recipient properties to do partition filtering

You can share a table partition that matches [data recipient properties](<../manage_recipients/_index.md>), also known as parameterized partition sharing.

Default properties include:

- `databricks.accountId`: The Azure Databricks account that a data recipient belongs to (Databricks-to-Databricks sharing only).
- `databricks.metastoreId`: The Unity Catalog metastore that a data recipient belongs to (Databricks-to-Databricks sharing only).
- `databricks.name`: The name of the data recipient.

You can create any custom property when you create or update a recipient.

Filtering by recipient property enables you to share the same tables, using the same share, across multiple Databricks accounts, workspaces, and users while maintaining data boundaries between them.

For example, if your tables include an Azure Databricks account ID column, you can create a single share with table partitions defined by Azure Databricks account ID. When you share, OpenSharing dynamically delivers to each recipient only the data associated with their Azure Databricks account.

![Diagram of parameter-based dynamic partition sharing in OpenSharing](<../../_media/parameterized_partitions_8a93c4_840521.png>)

Without the ability to dynamically partition by property, you would have to create a separate share for each recipient.

To specify a partition that filters by recipient properties when you create or update a share, you can use Catalog Explorer or the `CURRENT_RECIPIENT` SQL function in an Azure Databricks notebook or the Databricks SQL query editor:

Note

Recipient properties are available on Databricks Runtime 12.2 or above.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find the share you want to update and click its name.
4. Click **Manage assets > Add data assets**.
5. On the **Add tables** page, select the catalog and database that contain the table, then select the table.

   If you aren't sure which catalog and database contain the table, you can search for it by name, column name, or comment using workspace search. See [Search for workspace objects](<../../05_Workspace_UI/search/_index.md>).
6. (Optional) Click ![Speech bubble plus icon.](<../../_media/speechbubbleplusicon_77e838_a12ba1.svg>) under **Partition** column to add a partition.

   On the **Add partition to the table** dialog, add the property-based partition specification using the following syntax:

   ```
   (<column-name> = CURRENT_RECIPIENT().<property-key>)
   ```

   For example,

   ```
   (country = CURRENT_RECIPIENT().country)
   ```
7. Click **Save**.

#### SQL

Run the following command in a notebook or the Databricks SQL query editor:

```sql
ALTER SHARE <share-name> ADD TABLE <catalog-name>.<schema-name>.<table-name>
   PARTITION (<column-name> = CURRENT_RECIPIENT().<property-key>);
```

For example,

```sql
ALTER SHARE acme ADD TABLE acme.default.some_table
  PARTITION (country = CURRENT_RECIPIENT().country);
```
