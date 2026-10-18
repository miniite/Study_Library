---
id: "TOOLS/Databricks/MS_Learn/05_Workspace_UI/search/04_Limit_search_to_a_specific_object"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/05_Workspace_UI"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/search/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Search for workspace objects - Limit search to a specific object type

[← Semantic search](<03_Semantic_search.md>) · [Search tables and models in Unity Catalog-enabled workspaces →](<05_Search_tables_and_models_in_Unity.md>) · section 4/5 of [Search for workspace objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to search for Azure Databricks workspace objects, including notebooks, queries, dashboards, alerts, files, folders, libraries, tables, jobs, repos, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/search/](https://learn.microsoft.com/en-us/azure/databricks/search/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can search for items by type (such as files, folders, notebooks, libraries, tables, or repos) by clicking the object type on the **Search results** page, either from the **Type** drop-down list or from the tabs on the right side of the page. A text string is not required. If you leave the text field blank and then press Enter, the system searches for all objects of that type. Click a name from the list to open that item in the workspace. You can also use dropdown menus to further narrow search results for items of a specific type, such as by owner or last-modified date.

You can also specify filters in your search query in the search bar at the top of the UI. For example, you can include the following in your search query to search for tables you own: `type:table owner:me`. To learn more about how to specify your filters via syntax, apply filters on the **Search results** page and see how the query in the search bar automatically updates.

## Recover deleted objects

Workspace admins can locate deleted objects in user trash folders across the workspace by typing `trashed:true` into the search bar. They can then restore or permanently delete trashed objects. This feature is not available to non-admin users.

![Search user trash folders](<../../_media/recover_from_trash_4fe6be_5c50bd.png>)

## Popularity

Search uses popularity signals based on how often other users in your workspace are interacting with specific tables to improve how tables are ranked.

Without popularity boosting, you would have to query the tables returned in the search results to know which is the authoritative table. With popularity boosting, the most popular table is ranked higher so you don't have to guess which is the correct one. The popularity indicator ![Popularity indicator icon](<../../_media/popularity_indicator_6ed520_761dc4.png>) next to the table name in the search results reflects object ranking. You can also sort search results by popularity.

## Knowledge cards

When search can identify what you're looking for with high confidence, the top search result turns into a knowledge card. A knowledge card provides additional object metadata. Knowledge cards are supported for Unity Catalog managed tables.

![Example knowledge card](<../../_media/knowledge_card_40a694_ca8729.png>)
