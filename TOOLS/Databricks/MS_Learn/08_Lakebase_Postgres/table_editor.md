---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/table_editor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/table-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managing data with the tables editor

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/table-editor)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the Tables editor to easily view, edit, and manage your data and schemas in Lakebase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/table-editor](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/table-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **Tables editor** in Lakebase offers a visual interface for managing data and schemas. Use it to add, update, and delete records, filter data, and modify columns. You can also drop or truncate tables, export data in both JSON and CSV formats, and manage schemas, tables, views, and enums.

![Lakebase tables editor view](<../_media/lakebase_tables_editor_32bcf1_32a191.png>)

## Edit records

Edit individual entries directly within the table interface. Click a cell to modify its contents. You don't have to select `Enter` (though you can). Move your cursor to the next cell you want to modify. Click **Save x changes** when you're done.

## Add records

Add new records to your tables using the **Add record** button.

Note

- You must press `Enter` for your input to register. When editing existing fields, you don't have to do this. But for new fields, if you tab to the next cell, you'll lose your input.
- You can leave `DEFAULT` fields untouched and the cell will inherit the right value based on your schema definition. For example, defaults for boolean fields are automatically applied when you click **Save changes**.

## Toggle columns

You can simplify your view by hiding (or showing) individual columns in the table. You're not modifying content here. Clear a checked column to hide it, and re-select the column to show it again. The Tables editor saves your selections as a persistent filter.

![Lakebase tables editor toggle columns](<../_media/lakebase_tables_editor_toggle_columns_fd_2e7a6f.png>)

## Add filters

Use filters to store simplified views of your data that you can come back to later. You can use dropdown-filtering to select columns, conditions, and input text for the filter.

Each new filter is added as a **View** under your list of Tables.

![Lakebase tables editor filter view](<../_media/lakebase_tables_editor_filter_489d37_dc928d.png>)

## Delete records

Use the checkboxes to mark any unwanted records for deletion, or use the select-all checkbox for bulk deletion. Click **Delete x records** to complete the process.

## Export data

Use the checkboxes to mark records for export. Select the records you want to include in your export, then select **Export selected...** from the export drop-down menu.

Or select **Export all...** to download the entire contents of the table.

You can export to JSON, CSV, or XLSX.

![Lakebase tables editor export](<../_media/lakebase_tables_editor_export_569883_74b4fb.png>)

## Manage schemas

In addition to managing data, you can manage your database schema directly from the **Tables editor**. Schema management options include:

- Creating, altering, and dropping schemas
- Creating and altering tables
- Creating and altering views
- Creating enums
- Refreshing the database schema

![Lakebase tables editor schema](<../_media/lakebase_tables_editor_schema_b944f2_f404f7.png>)

## Database studio view

Use **Database studio** to explore your database objects—including schemas, tables, views, roles, and policies—all in one place.

To open the view, select **Database studio** from the **Tables editor**.

![Lakebase tables editor select data studio](<../_media/lakebase_tables_editor_data_studio_1baf5_d46faa.png>)

Use the top navbar to go to different database objects and views.

![Lakebase tables editor data studio view](<../_media/lakebase_tables_editor_data_studio_view_8c82cc.png>)

## Troubleshoot

**HTTP 507 "response is too large":** If the Tables editor displays an HTTP 507 error with the message "response is too large (max is 67108864 bytes)", the table preview has exceeded the maximum supported result size of 64 MB. This can occur when previewing tables with large payloads, such as columns containing large `BYTEA` values. This is a preview size limitation. To view or query the data, connect to Lakebase from a PostgreSQL client. See [Postgres clients](<postgres_clients.md>).

**"Failed to fetch" or "Unknown error":** If the Tables editor displays one of these messages and your workspace uses Private Link, confirm that the workspace-level inbound Private Link endpoint (port 443) is correctly configured. See [Troubleshoot Private Link connectivity](<private_link.md#troubleshoot>).
