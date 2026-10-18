---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ml_capabilities/02_Prepare_and_serve_features"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks data science and ML capabilities - Prepare and serve features

[← Exploratory data analysis](<01_Exploratory_data_analysis.md>) · [Train ML models →](<03_Train_ML_models.md>) · section 2/8 of [Azure Databricks data science and ML capabilities](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Use Databricks for building, deploying, and monitoring machine learning models at scale across the full ML lifecycle.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks simplifies data for ML by unifying governance of data and ML workloads. With all data managed under [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) with fine-grained access controls, you can adjust data engineering and ML boundaries to fit your organization. Data can be prepared for ML using any [data engineering tools](<../../07_Data_Engineering/data_engineering.md>) such as [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>). Features are managed in a [Feature Store](<../feature_store/_index.md>) for both batch and real-time serving, with a single, governed source of truth for features.

[Genie Code](<../../11_Genie/ds_agent.md>) accelerates data discovery and preparation by browsing Unity Catalog to discover relevant tables, suggesting feature transformations, and generating code for ingestion and feature pipelines.

| Feature type | Features |
| --- | --- |
| Batch features | - [Feature tables](<../feature_tables_uc/_index.md>) in Unity Catalog store precomputed batch features with automatic lineage and governance. Teams discover and reuse existing features rather than rebuilding pipelines from scratch. - [Feature Views](<../feature_views/_index.md>) provide a new API for defining features which can then be used for batch or real-time feature computation. |
| Real-time features | - For precomputed features, [online feature stores](<../online_feature_store/_index.md>) serve feature tables for real-time model serving use cases. - When featurization inputs are only available at serving time, [feature serving](<../feature_function_serving/_index.md>) has on-demand feature computation to complement feature tables. Features are defined as functions, rather than precomputed. - [Feature Views](<../feature_views/_index.md>) provide a new API for defining features which can then be used for batch or real-time feature computation. |
| Unstructured data | [AI Search](<../../13_Develop_agents/ai_search/_index.md>) allows serving unstructured data and running semantic search. |
