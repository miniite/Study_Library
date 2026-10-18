---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/run_queries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/sql-editor/run-queries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run and share queries in the new SQL editor

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/user/sql-editor/run-queries)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to run, share, and collaborate on queries in the new Databricks SQL editor.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/sql-editor/run-queries](https://learn.microsoft.com/en-us/azure/databricks/sql/user/sql-editor/run-queries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to run queries, share them with collaborators, and edit them together in real time.

## Run a single query or multi-statement queries

You can write multi-statement queries into a single editor tab. To use multiple query statements in a single tab, end each statement with a semicolon (`;`).

To run a single query:

1. Select a SQL warehouse.
2. Highlight a query in the SQL editor (if multiple queries are in the query pane).
3. Press **Ctrl/Cmd + Enter** or click **Run (1000)** to display the results as a table in the results pane.

Note

By default, **Run all statements** and **Limit 1000** are selected.

- To run only the active statement, clear **Run all statements**.
- If a query is saved with the **Limit 1000** setting, this setting applies to all query runs. To return all rows (up to 64,000 rows or 10 MB, whichever is smaller), clear **LIMIT 1000** from the **Run (1000)** drop-down menu. To specify a different limit on the number of rows, add a `LIMIT` clause in your query.

## Terminate a query

To terminate a query while it is running, click **Cancel**. An administrator can stop an running query that another user started by viewing the [Terminate an executing query](<query_history.md#terminate-an-executing-query>).

## Copy the legacy query ID

To get the legacy query ID for a query that you migrated to the new SQL editor, copy it from the **File** menu. The legacy query ID can be useful for API calls or other integrations that reference it.

1. Open the query in the new SQL editor.
2. Click the kebab menu ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) at the top of the editor.
3. Click **File** > **Copy legacy query ID**.

## Open a query from its legacy query ID

If you have a legacy query ID, you can open the query directly in the SQL editor by appending the ID to your workspace URL:

```
https://<databricks-instance>/editor/queries/uuid/<legacy-query-id>
```

Replace `<databricks-instance>` with your workspace URL and `<legacy-query-id>` with the legacy query ID. Databricks resolves the ID and opens the query.

Note

If the query isn't enabled for the new SQL editor yet, it opens in the legacy SQL editor. Use the **New SQL editor** toggle to switch it to the new editor.

## Share a query

The new SQL editor handles permissions in two parts:

**Interactive execution**: Queries in the new SQL editor always run using **Run as viewer** credentials. Query results are accessible to anyone who has access to the query. Users with CAN EDIT permissions or higher can modify the shared query draft. Additionally, unsaved edits are visible to anyone with CAN VIEW permissions or higher. Users must have at least CAN USE permission on the associated warehouse to run queries.

**Credential settings:** The permission settings for legacy alerts and [Workflows](<../07_Data_Engineering/jobs.md>) are the same as those for the legacy SQL editor. Depending on your preferences, these assets can be run using either the owner's or the viewer's credentials.

See [Configure query permissions](<queries.md#share>) to learn about **Run as owner** and **Run as viewer** credential settings. See [Query ACLs](<../26_Security_compliance/access_control/08_MLflow_model_ACLs.md#query-acls>) to learn how to manage access to the query object.

## Collaborate on queries in real time



After sharing the query, you can coauthor or debug queries live through collaborative editing. Editors can also comment on individual lines of code to ask questions or add suggestions.
