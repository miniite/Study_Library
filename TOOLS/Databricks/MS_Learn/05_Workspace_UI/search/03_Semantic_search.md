---
id: "TOOLS/Databricks/MS_Learn/05_Workspace_UI/search/03_Semantic_search"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/05_Workspace_UI"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/search/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Search for workspace objects - Semantic search

[← Search results page](<02_Search_results_page.md>) · [Limit search to a specific object type →](<04_Limit_search_to_a_specific_object.md>) · section 3/5 of [Search for workspace objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to search for Azure Databricks workspace objects, including notebooks, queries, dashboards, alerts, files, folders, libraries, tables, jobs, repos, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/search/](https://learn.microsoft.com/en-us/azure/databricks/search/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

You can use natural language to search Unity Catalog tables. Search returns results that have related semantic meaning.

For example, the search query “What should I use for geographies” focuses on “geographies” and finds related terms containing geographic attributes such as cities, countries, territories, and geo-locations.

Search can also understand patterns in your search queries by separating what might be a search term from a filter, which means that natural language queries are even more powerful.

For example, the search query “Show me tables about inspections” is broken down so that “inspections” is the key term and “table” is the type of object the user is searching for.
