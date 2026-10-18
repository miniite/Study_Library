---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/materialized_features"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialize Feature Views

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features)

<!-- explainer:start -->
> **From Microsoft Learn** - Materialize Databricks Feature Views to offline Delta tables or online stores so they can be reused for model training, batch scoring, and online serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you have created your Feature View definitions, which are stored in Unity Catalog, you can produce feature data from your source table using the feature definitions. This process is called materializing your features. Azure Databricks creates and manages Lakeflow pipelines to populate tables in Unity Catalog for model training and batch scoring or online serving.

For information about serving Feature Views, see [Serve Feature Views](<../serve_declarative_features/_index.md>).

To remove materialized values for selected entities, see [Purge feature values for entities](<../purge_feature_entities.md>).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [ColumnSelection materialization](<02_ColumnSelection_materialization.md>)
3. [Materialize freshness-bounded latest values](<03_Materialize_freshness_bounded_late.md>)
4. [On-demand features and materialization](<04_On_demand_features_and_materializa.md>)
5. [Permissions](<05_Permissions.md>)
6. [API data structures](<06_API_data_structures.md>)
7. [Background resource cleanup](<07_Background_resource_cleanup.md>)
8. [Limitations](<08_Limitations.md>)
