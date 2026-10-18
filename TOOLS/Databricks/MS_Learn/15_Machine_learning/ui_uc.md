---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ui_uc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/ui-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Explore feature tables in Unity Catalog

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/ui-uc)

<!-- explainer:start -->
> **From Microsoft Learn** - Discover, search, and manage feature tables in Unity Catalog using the Features UI and Catalog Explorer.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/ui-uc](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/ui-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With Feature Tables in Unity Catalog, all of the benefits of Unity Catalog are available for all feature tables, including the following:

- Feature discovery. You can browse and search for features by feature table name, feature, comment, or tag.
- Governance. Feature tables, functions, and models are all governed by Unity Catalog. When you train a model, it inherits permissions from the data it was trained on.
- Lineage. When you create a feature table in Azure Databricks, the data sources used to create the feature table are saved and accessible. For each feature in a feature table, you can also access the models, notebooks, jobs, and endpoints that use the feature.
- Cross-workspace access. Feature tables, functions, and models are automatically available in any workspace that has access to the catalog.

You can use any Delta table in Unity Catalog that includes a primary key constraint as a feature table. For information about managing tables in Unity Catalog, including privileges, lineage, and tags, see [What is Unity Catalog?](<../27_Unity_Catalog/unity_catalog.md>).

You can also explore and manage feature tables using the Features UI. To access the Features UI, click ![Feature Store Icon](<../_media/feature_store_icon_b6950a_14a15f.png>) **Features** in the sidebar. Select a catalog with the catalog selector to view all of the available feature tables in that catalog, along with the following metadata:

- Who owns the feature table.
- Online stores where the feature table has been published.
- The last time a notebook or job wrote to the feature table.
- Key-value tags added to the feature table.
- Text comments describing the feature table.

![Feature store page](<../_media/feature_store_ui_uc_c313b1_2dfaf4.png>)

Note

Any table managed by Unity Catalog that has a primary key is automatically a feature table and appears on this page. If you don't see a table on this page, see how to [add a primary key constraint on the table](<feature_tables_uc/_index.md>).

## Search and browse for feature tables

Use the search box to search for feature tables. To limit the search to a catalog, use the **Catalogs** selector. You can enter all or part of the name of a feature table, a feature, a comment, or a tag of the feature table. Search text is case-insensitive.

![Feature search example](<../_media/feature_search_example_uc_b08dc6_c1d734.png>)

You can also use the tag selector to filter feature tables with a specific tag.

## Explore and manage feature tables with Catalog Explorer

Click the feature table name to [explore and manage feature table in Catalog Explorer](<../06_Data_guides/catalog_explorer.md>).

## Find features and feature tables using Genie Code

[Genie Code](<../11_Genie/features_capabilities.md>) can help you find features or feature tables. In your `/findTables` query, mention “features” or “feature tables”. For example, “/findTables features related to movie ratings” or “/findTables feature tables related to movie ratings”.

## Browse Feature Views

This page covers feature tables. To browse Feature View definitions and their materialization status instead, see [Explore Feature Views in Unity Catalog](<explore_feature_views.md>).
