---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/table_insights"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/discover/table-insights"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View table insights and popularity

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/discover/table-insights)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Catalog Explorer to view table insights and the popularity of tables and columns, giving you an understanding of how data is being used in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/discover/table-insights](https://learn.microsoft.com/en-us/azure/databricks/discover/table-insights); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the Insights tab in Catalog Explorer to view usage trends and frequent queries, users, dashboards, notebooks, and joined tables for any table registered in Unity Catalog. The Insights tab includes a **Table usage in the last 30 days** graph and sections listing frequent activity for the past month. Catalog Explorer also shows the relative popularity of tables and columns based on recent query activity. See [Popularity](#popularity).

This information can help you answer questions like:

- Can I trust this data?
- What are some good ways to use this data?
- Which users can answer my questions about this data?

Note

The queries listed on the Insights tab are limited to queries performed using Databricks SQL.

## Requirements

You must have the following permissions to view frequent queries and user data on the Insights tab.

In Unity Catalog:

- `SELECT` privilege on the table.
- `USE SCHEMA` privilege on the table's parent schema.
- `USE CATALOG` privilege on the table's parent catalog.

Metastore admins have these privileges by default. See [Manage privileges in Unity Catalog](<../27_Unity_Catalog/manage_privileges/_index.md>).

In Databricks SQL:

- CAN VIEW permissions on the queries. You will not see queries that you do not have permission to view. See [Query ACLs](<../26_Security_compliance/access_control/_index.md>).

## View the Insights tab

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog** to open Catalog Explorer.
2. Search for or navigate to the table you want insights on.

   See [Search for workspace objects](<../05_Workspace_UI/search/_index.md>) and [Explore database objects](<database_objects_e3b4c9/_index.md>).
3. On the table page, click the **Insights** tab.

   The **Table usage in the last 30 days** graph and sections for frequent users, queries, dashboards, notebooks, and joined tables appear.

![The Insights tab showing the Table usage graph and Frequent sections.](<../_media/data_lineage_insights_tab_7764fd_28cdc3.png>)

The **Table usage in the last 30 days** graph and **Frequent joined tables** section are metastore-scoped and show activity across all workspaces attached to the metastore. The **Frequent users**, **Frequent queries**, **Frequent dashboards**, and **Frequent notebooks** sections are workspace-scoped and show activity in the current workspace only. If the usage graph shows activity but the "Frequent" sections appear empty or incomplete, the queries likely originated from a different workspace. To query user activity across all workspaces programmatically, use the [lineage system tables](<../25_Administration/lineage/_index.md>).

## Popularity

Popularity reflects how frequently a table or its columns are queried over the last 30 days. Use these signals to identify the most-used data as you explore a schema or table.

**Table popularity**: To find the most popular tables in a schema, open the schema's **Overview** tab and sort the tables by popularity. The popularity metric is determined by the total number of interactive reads of a table, including reads from JDBC, the SQL Statement Execution API, SQL connectors, and sample data clicks in Catalog Explorer. Hover over a table's popularity icon to see how many times it was queried in the last 30 days.

![Tables in a schema sorted by popularity, with a tooltip showing how many times a table was queried in the last 30 days.](<../_media/table_popularity_fb4d29_a85785.png>)

**Column popularity**: To find the most popular columns in a table, open the table's **Overview** tab and sort the columns by popularity. Column popularity is based on queries against the table over the last 30 days. Hover over a column's popularity icon to see the approximate percentage of queries that used the column in the last 30 days.

![Columns in a table with popularity icons, with a tooltip showing the percentage of queries that used a column in the last 30 days.](<../_media/column_popularity_a67b09_bfc86b.png>)

## Limitations

- The frequent queries metric only captures saved queries in the SQL editor.
