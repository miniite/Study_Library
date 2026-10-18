---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/catalog_explorer"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/catalog-explorer/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Catalog Explorer?

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/catalog-explorer/)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Catalog Explorer to discover and manage data, schemas, tables, models, functions, and other AI assets on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/catalog-explorer/](https://learn.microsoft.com/en-us/azure/databricks/catalog-explorer/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks Catalog Explorer provides a UI to explore and manage data, schemas (databases), tables, models, functions, and other AI assets. To open Catalog Explorer, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar.

## What can you do with Catalog Explorer?

Catalog Explorer has two primary functions:

- Finding data assets.

  For example, you can use Catalog Explorer to view schema details, preview sample data, see table and model details, and explore entity relationships. To learn how to use Catalog Explorer to discover data, see [Discover data](<discover.md>) and the articles listed below.
- Managing Unity Catalog and OpenSharing.

  For example, you can use Catalog Explorer to create catalogs, create shares, manage external locations, view and change object ownership, and grant and revoke permissions on all objects. To learn how to use Catalog Explorer to manage Unity Catalog and OpenSharing, see [What is Unity Catalog?](<../27_Unity_Catalog/unity_catalog.md>).

Catalog Explorer also supports the following AI-assisted data discovery tools:

- AI-generated comments on data and AI objects, such as catalogs, tables, columns, volumes, and models. See [Add AI-generated comments to Unity Catalog objects](<ai_comments.md>).
- Genie Code for prompt-driven information about table lineage and insights. See [Get lineage using Genie Code](<../27_Unity_Catalog/data_lineage/_index.md>).
- Natural language sample data exploration (Public Preview) to help you assess whether a dataset fits your needs before diving deeper. See [Explore table data using an LLM](<database_objects_e3b4c9/_index.md>).

Note

The Catalog Explorer UI is not live in all Azure Databricks workspaces. For information about the previous UI, see [Explore and create tables in DBFS](https://learn.microsoft.com/en-us/azure/databricks/archive/legacy/data-tab).
