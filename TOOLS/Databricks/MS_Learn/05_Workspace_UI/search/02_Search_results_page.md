---
id: "TOOLS/Databricks/MS_Learn/05_Workspace_UI/search/02_Search_results_page"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/05_Workspace_UI"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/search/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Search for workspace objects - Search results page

[← Intelligent search](<01_Intelligent_search.md>) · [Semantic search →](<03_Semantic_search.md>) · section 2/5 of [Search for workspace objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to search for Azure Databricks workspace objects, including notebooks, queries, dashboards, alerts, files, folders, libraries, tables, jobs, repos, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/search/](https://learn.microsoft.com/en-us/azure/databricks/search/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The full-page search experience gives you more space to see results, more metadata for your objects, and more filters to narrow down your results.

To filter search results by object type, object owner, or last modified date on the **Search results** page, do the following:

1. Click the **Search** field in the top bar of the Azure Databricks workspace or use the keyboard shortcut Command-P, and then press Enter.

   The **Search results** page opens.
2. Enter your search criteria.
3. Select an item from the list.

You can search by text string, by object type, or both. After you type your search criteria and press **Enter**, the system searches the names of all queries, dashboards, alerts, files, folders, notebooks, libraries, repos, partners, and Marketplace listings in the workspace that you have access to. If your workspace is [enabled for Unity Catalog](<../../27_Unity_Catalog/enable_workspaces.md>), the system also searches table names, table comments, column names, and column comments.

## Search by text string

To search for a text string, type the string into the search field and then press Enter. The system searches the names of all objects in the workspace that you have access to. It also searches text in notebook commands, but not in non-notebook files.

You can place quotation marks around your search entry to narrow search results to only documents that contain your exact phrase.

Exact match search supports the following:

- Basic quotation marks (for example, `"spark.sql("`)
- Escaped quotation marks (for example, `"spark.sql(\"select"`)

Exact match search doesn't support the following:

- With quotation marks and without quotation marks (for example, `"spark.sql" partition`)
- Multiple quotation marks (for example, `"spark.sql" "partition"`)
