---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_function_serving"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve feature tables

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving)

<!-- explainer:start -->
> **From Microsoft Learn** - Serve feature tables from Unity Catalog for real-time access using Feature Serving endpoints backed by a FeatureSpec, for models and applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Feature tables can be served in two ways:

- **Model serving**: Deploy a model that was trained on feature tables. The same endpoint is used for both feature lookup and model inference. The endpoint [looks up or computes feature values automatically](<../automatic_feature_lookup.md>), using the lineage tracked when the model was logged. Use this to serve model predictions.
- **Feature Serving**: Deploy a [`FeatureSpec`](<../concepts_4edb7e.md#featurespec>) that references feature tables directly, without a model. The endpoint returns the requested feature outputs. Use this when an application needs feature values rather than model predictions. If you ultimately are using features for model inference, Databricks recommends using model serving directly.

Both approaches support precomputed and on-demand features.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Create a `FeatureSpec`](<02_Create_a_FeatureSpec.md>)
3. [Add Python dependencies](<03_Add_Python_dependencies.md>)
4. [Create an endpoint](<04_Create_an_endpoint.md>)
5. [Query an endpoint](<05_Query_an_endpoint.md>)
6. [Update an endpoint](<06_Update_an_endpoint.md>)
7. [Update dependencies of a live Feature Serving endpoint](<07_Update_dependencies_of_a_live_Feat.md>)
8. [Delete an endpoint](<08_Delete_an_endpoint.md>)
