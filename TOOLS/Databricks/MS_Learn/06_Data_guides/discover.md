---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/discover"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/discover/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Discover data

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/discover/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to find datasets, list files, explore data descriptions, and discover tables on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/discover/](https://learn.microsoft.com/en-us/azure/databricks/discover/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides a suite of tools and products that simplify the discovery of data assets that are accessible through the Databricks Data + AI Platform. This article provides an opinionated overview of how you can discover and preview data that has already been configured for access in your workspace.

- To connect to data sources, see [Connect to data sources and external services](<connect.md>).
- For information about gaining access to data in the Databricks Marketplace, see [What is Databricks Marketplace?](<../10_Data_sharing/marketplace.md>).

Topics in this section focus on exploring data objects and data files. If you're looking for information about working with assets such as notebooks, SQL queries, libraries, and models, see [Workspace UI](<../05_Workspace_UI/workspace.md>).

If you're seeking guidance around generating summary statistics for datasets or other tasks associated with exploratory data analysis (EDA), see [Exploratory data analysis on Azure Databricks: Tools and techniques](<exploratory_data_analysis.md>).

## How can you discover data assets?

Data discovery tools on Azure Databricks fall into the following general categories:

- AI-assisted insights, summary, and search.
- Keyword search.
- Catalog exploration using the UI.
- Programmatic listing and metadata exploration.

Data discovery tools are optimized for data governed by Unity Catalog. Data assets that have not been registered as Unity Catalog objects might not be discoverable using some of these approaches.

## Find data using the UI

- **Genie One**: Browse assets shared with you, search by name, ask data questions in natural language, and filter by domain. See [Use Genie One](<../11_Genie/genie_one/_index.md>).
- **Discover page**: A curated browsing experience that lets you explore data assets organized by domains. Curators can highlight key assets for their organization, and consumers can browse by domain or asset type. See [Discover page](<discover_page/_index.md>).
- **Catalog Explorer**: Provides tools for exploring and governing data assets. Access Catalog Explorer using the ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the workspace sidebar. Use the **Insights** tab to learn how data is being used in your workspace. See [What is Catalog Explorer?](<catalog_explorer.md>) and [View table insights and popularity](<table_insights.md>).
  - **Notebooks and SQL editor**: Also provide a catalog navigator for exploring database objects. Click the **Catalog** icon in the editor sidebar to expand or collapse the catalog navigator without leaving your code editor.

## Explore data programmatically

You can use the `SHOW` command on all database objects to discover assets registered to Unity Catalog. Use the `LIST` command, the `%fs` magic command, or Databricks Utilities to list files.

See [Explore storage and find data files](<files.md>) and [Explore database objects](<database_objects_e3b4c9/_index.md>).

## Review data comments

You can review comments to learn about the contents of datasets available in your lakehouse. Comments can be set on data objects including catalogs, schemas, tables, and columns. You can view comments in Catalog Explorer or using the `DESCRIBE` command for an object.

Catalog Explorer can provide AI-generated comments for tables, which makes it easy for data asset owners to provide a rich overview of datasets. See [Add AI-generated comments to Unity Catalog objects](<ai_comments.md>).

Users can also optionally provide comments on tables and other database objects using markdown, which is rendered in Catalog Explorer. See [Add comments to data and AI assets](<comments.md>).

## Search for tables in your lakehouse

You can use the search bar in Azure Databricks to find tables registered to Unity Catalog. You can either perform a keyword search or use semantic search to find datasets or columns that relate to your search query. Search only returns results for tables that you have permission to see. Search reviews table names, column names, table comments, and column comments. See [Search for workspace objects](<../05_Workspace_UI/search/_index.md>).
