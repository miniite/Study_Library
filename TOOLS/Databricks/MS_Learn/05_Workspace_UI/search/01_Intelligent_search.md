---
id: "TOOLS/Databricks/MS_Learn/05_Workspace_UI/search/01_Intelligent_search"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/05_Workspace_UI"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/search/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Search for workspace objects - Intelligent search

[← overview](<_index.md>) · [Search results page →](<02_Search_results_page.md>) · section 1/5 of [Search for workspace objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to search for Azure Databricks workspace objects, including notebooks, queries, dashboards, alerts, files, folders, libraries, tables, jobs, repos, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/search/](https://learn.microsoft.com/en-us/azure/databricks/search/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks search uses [Databricks AI](<../../11_Genie/databricks_ai.md>) to provide a more intelligent AI-powered search experience. AI-generated comments use LLMs to automatically add descriptions and tags to tables and columns managed by Unity Catalog. These comments make the search engine aware of unique company jargon, metrics, and semantics, giving it the context needed to make search results more relevant, accurate, and actionable.

## Navigational search

To search the workspace using navigational search in the top bar of the UI, do the following:

1. Click the **Search** field in the top bar of the Azure Databricks workspace or use the keyboard shortcut Command-P.

   ![Navigational search bar](<../../_media/navigational_search_19b864_c8f2d1.png>)

   Your recent files, notebooks, queries, alerts, and dashboards are listed under **Recents**, sorted by the last opened date.
2. Enter your search criteria.

   Recent objects in the list are filtered to match your search criteria. Navigational search might also suggest other objects that match your criteria. To perform a complete search of the workspace, use the **Search results** page.
3. Select an item from the list.
