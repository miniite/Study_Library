---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/write_queries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/sql-editor/write-queries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Write queries in the new SQL editor

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/user/sql-editor/write-queries)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect to compute, browse data assets, and write queries in the new Databricks SQL editor.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/sql-editor/write-queries](https://learn.microsoft.com/en-us/azure/databricks/sql/user/sql-editor/write-queries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to connect to a SQL warehouse, browse files and data, and write queries in the new Databricks SQL editor.

## Connect to compute

You must have at least CAN USE permissions on a SQL warehouse to run queries. You can use the drop-down near the top of the editor to see available options. To filter the list, enter text in the search box.

![Compute selector drop-down showing the connected SQL warehouse, recent resources, and active resources, with the warehouse running status indicator highlighted.](<../_media/sql_warehouse_selector_358479_8f18bc.png>)

If you have a default SQL warehouse, the SQL editor automatically uses it when you create a query. If no default warehouse is set, you select from an alphabetical list of available warehouses. Subsequent queries use the last selected warehouse. To set a default warehouse, see [Set a user-level default warehouse](<../18_Compute/create/_index.md>).

The icon next to the SQL warehouse indicates the status:

- Running ![Running](<../_media/endpoint_running_3c5c85_4d1414.png>)
- Stopped ![Stopped](<../_media/endpoint_stopped_2d2414_5f0581.png>)

Note

If there are no SQL warehouses in the list, contact your workspace administrator.

The selected SQL warehouse will restart automatically when you run your query. See [Start a SQL warehouse](<../18_Compute/sql_warehouse.md#start>) to learn other ways to start a SQL warehouse.

## Browse assets and get help

Use the left pane in the SQL editor to find workspace files, view data objects, and get help from Genie Code.

![The left pane in the SQL editor includes tabs for the workspace file browser, schema browser, and Genie Code.](<../_media/left_side_pane_69b61d_e4d702.png>)

### Browse workspace files

Click ![Folder Icon](<../_media/folder_3e4819_932b92.png>) the folder icon to open your workspace user folder. You can go to all of the workspace files you have access to from this part of the UI.

### Browse data objects

If you have metadata read permission, the schema browser in the SQL editor shows the available databases and tables. You can also browse data objects from [Catalog Explorer](<../06_Data_guides/catalog_explorer.md>).

You can navigate Unity Catalog-governed database objects in Catalog Explorer without active compute. To explore data in the `hive_metastore` and other catalogs not governed by Unity Catalog, you must attach to compute with appropriate privileges. See [Data governance with Unity Catalog](<../27_Unity_Catalog/data_governance.md>).

Note

If no data objects exist in the schema browser or Catalog Explorer, contact your workspace administrator.

Click ![Refresh Schema Icon](<../_media/refresh_schema_icon_9df5d4_c63ab7.png>) near the top of the schema browser to refresh the schema. You can enter text in the search bar to filter assets by name. Click the ![Filter icon.](<../_media/filtericon_1da994_2884a6.svg>) filter icon to filter objects by type.

Click the name of an object in the browser to see more details on the object. For example, click a schema name to show the tables in that schema. Click a table name to show the columns in that table.

### Get help from Genie Code

Click ![Sparkle genie code icon.](<../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) Genie Code icon to open a chat window with Genie Code. Click a suggested question or enter your own question to interact with Genie Code.

## Create a query

You can enter text to create a query in the SQL editor. You can insert elements from the schema browser to reference catalogs and tables.

1. Enter your query in the SQL editor.

   The SQL editor supports autocomplete. As you type, autocomplete suggests completions. For example, if a valid completion at the cursor location is a column, autocomplete suggests a column name. If you type `select * from table_name as t where t.`, autocomplete recognizes that `t` is an alias for `table_name` and suggests the columns inside `table_name`. You can also use autocomplete to reference [query snippets](<query_snippets.md>).

   ![Autocomplete suggesting column names from the table aliased as sc after the user types sc..](<../_media/autocomplete_alias_009cf2_9d6ab5.png>)
2. (Optional) When you are done editing, click **Save**. By default, the query is saved to your user Home folder. To save the query to a different location, select the target folder and click **Move**.

Note

New queries are automatically named **New query** with the creation timestamp appended in the title. By default, new queries created without a specific folder context are created in the **Drafts** folder in your home directory. When new queries are saved or renamed, they are removed from **Drafts**.

### Query data sources

You can identify a query source using a [fully-qualified table name](<../06_Data_guides/query/_index.md>) in the query itself or by selecting a combination of catalog and schema from the drop-down selectors along with the table name in the query. A fully-qualified table name in the query overrides the catalog and schema selectors in the SQL editor. If a table or column name includes spaces, wrap those identifiers in backticks in your SQL queries.

Note

The maximum number of results returned in a table is 64,000 rows or 10MB, whichever is smaller.

The following examples demonstrate how to query various table-like objects that you can store in a catalog.

### Query a standard table or view

The following example queries a table from the `samples` catalog.

```sql
SELECT
  o_orderdate,
  o_orderkey,
  o_custkey,
  o_totalprice,
  o_shippriority
FROM
  samples.tpch.orders
```

### Query a metric view

The following example queries a metric view that uses a table from the samples catalog as its source. It evaluates the three listed measures and aggregates over `Order Month` and `Order Status`. It returns results sorted by `Order Month`. To create a similiar metric view in your workspace, see [Tutorial: build a metric view with joins and data modeling](<../27_Unity_Catalog/tpch_example/_index.md>).

All measure evaluations must be wrapped in the `MEASURE` function. See [`measure` aggregate function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/measure).

```sql
SELECT
 `Order Month`,
 `Order Status`,
 MEASURE(`Order Count`),
 MEASURE(`Total Revenue`),
 MEASURE(`Total Revenue per Customer`)
FROM
 orders_metric_view
GROUP BY ALL
ORDER BY 1 ASC;
```

### Optimize a query with Genie Code

Click the ![Sparkle genie code icon.](<../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) Genie Code icon on the right side of the editor to get inline help and suggestions when writing queries. The `/optimize` slash command prompts Genie Code to evaluate and optimize queries. For more information, see  [Optimize Python, PySpark, and SQL code](<../11_Genie/code_assistant/_index.md>).

![An optimized query generated using the /optimize command with Genie Code](<../_media/optimize_a89e4d_57e92d.png>)

## Edit multiple query tabs

By default, the SQL editor uses tabs so you can open and edit multiple queries simultaneously. To open a new tab, click **+**, then select **Create new query** or **Open existing query**. Click **Open existing query** to see a list of queries. The **For you** tab offeres a curated list of sugestions based on your usage. Use the **All** tab to find any query that you have access to.

![Open existing query dialog showing the For you tab with suggested queries, recent queries, and favorites.](<../_media/new_queries_dialog_6c6d13_2787b2.png>)

## Save a query

Query content in the new SQL editor is continuously autosaved. The **Save** button controls whether the draft query content should be applied to related assets, like workflows or legacy alerts. If the query is shared with the **Run as owner** credential, only the query owner can use the **Save** button to propagate changes. If the credential is set to **Run as viewer**, any user with at least `CAN MANAGE` permission can save the query.

## Source control a query

Databricks SQL query files (extension: `.dbquery.ipynb`) are supported in [Databricks Git folders](<../23_Developers/repos.md>). You can use a Git folder to source control your query files and to share them in other workspaces with Git folders that access the same Git repository. If you choose to opt out of the new SQL editor after committing or cloning a query in a Databricks Git folder, delete and reclone that Git folder to avoid unexpected behaviors.
