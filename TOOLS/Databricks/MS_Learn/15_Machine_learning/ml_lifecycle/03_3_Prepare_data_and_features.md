---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ml_lifecycle/03_3_Prepare_data_and_features"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Machine learning lifecycle - 3. Prepare data and features

[← 2. Explore and understand the data](<02_2_Explore_and_understand_the_data.md>) · [4. Train models and track experiments →](<04_4_Train_models_and_track_experimen.md>) · section 3/8 of [Machine learning lifecycle](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Understand the end-to-end ML lifecycle on Databricks, from use-case scoping and data preparation through training, evaluation, staging, production deployment, and ongoing monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With the data understood, turn the raw sources and transformations identified during EDA into features for ML models. Assess your data pipelines for training and serving, including speed, volume, freshness, and ownership of data sources. The boundary between **data engineering** (preparing and transforming data) and **feature engineering** (deriving ML inputs) is fuzzy. On Azure Databricks, data engineering and ML share the same platform and governance layer in [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>), so data prepared by one team can be made available immediately as features for another, without data movement or duplicated pipelines.

Search for existing data and feature definitions:

- Explore data and features available in [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>). If your organization has related models in place, use Unity Catalog lineage to discover data sources and features used for those models.
- [Workspace search](<../../05_Workspace_UI/search/_index.md>) can help you to discover what governed data, models, or applications already exist.

Create and manage new assets as needed:

- See [Data engineering with Databricks](<../../07_Data_Engineering/data_engineering.md>) for more on tools for data ingestion and engineering, including [Lakeflow Designer](<../../07_Data_Engineering/designer.md>) for an AI-assisted, no-code experience.
- Use the [Feature Store](<../feature_store/_index.md>) to define and manage features as reusable, governed assets. The same feature definitions are used in training and production, with support for batch and real-time data ingestion and for batch and real-time serving.

Use [Genie Code](<../../11_Genie/ds_agent.md>) to accelerate data discovery and preparation by browsing Unity Catalog to discover relevant tables, suggesting feature transformations, and generating starter code for ingestion and feature pipelines.
