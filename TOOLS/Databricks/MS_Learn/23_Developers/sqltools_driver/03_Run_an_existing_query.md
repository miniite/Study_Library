---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sqltools_driver/03_Run_an_existing_query"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqltools-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Driver for SQLTools for Visual Studio Code - Run an existing query

[← Connect to a schema](<02_Connect_to_a_schema.md>) · [Send usage logs to Databricks →](<04_Send_usage_logs_to_Databricks.md>) · section 3/4 of [Databricks Driver for SQLTools for Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to use the Databricks Driver for SQLTools along with Visual Studio Code to explore SQL objects and to run SQL queries in remote Databricks SQL warehouses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqltools-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqltools-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This procedure assumes that you have successfully connected to at least one warehouse.

1. In the **Connections** pane, expand the connection group, if one exists for your target connection.
2. Double-click or expand the target connection for your warehouse.
3. With the connection selected, open any file with the file extension of `.sql`, or select any group of continuous SQL statements in any editor that was previously opened.
4. To run the SQL query from an open `.sql` file, with your `.sql` file's contents displayed in the editor, click **Run on active connection** in the editor. The query's results display in a new editor tab.
5. To run a selected group of continuous SQL statements in an editor that was previously opened, right-click your selection, and then click **Run Selected Query**. The query's results display in a new editor tab.
