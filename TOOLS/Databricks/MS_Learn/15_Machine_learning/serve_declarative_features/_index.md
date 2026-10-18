---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/serve_declarative_features"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/serve-declarative-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve Feature Views

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/serve-declarative-features)

<!-- explainer:start -->
> **From Microsoft Learn** - Serve Feature Views online using model serving endpoints and Feature Serving endpoints backed by a FeatureSpec.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/serve-declarative-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/serve-declarative-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can serve Feature Views online in two ways:

- **Model serving**: Deploy a model that was trained on Feature Views. The endpoint looks up or computes feature values automatically, using the lineage tracked when the model was logged. Use this to serve model predictions.
- **Feature Serving**: Deploy a [`FeatureSpec`](<../feature_function_serving/_index.md>) that references Feature Views directly, without a model. The endpoint returns the requested feature outputs. Use this when an application needs feature values rather than model predictions.

Both approaches support precomputed and on-demand features. Table- and stream-backed leaf features must have [supported online materializations](<../materialized_features/_index.md>). `RequestSource` supplies values from the request, and `CustomUDF` computes features on demand. For a `CustomUDF` with `FeatureViewSource`, serving resolves upstream dependencies and evaluates the feature dependency graph automatically.

Register the requested features and all of their transitive upstream features in Unity Catalog. Materialize only the table- and stream-backed leaves, not the request-time or derived `CustomUDF` features.

## Sections (read in order)

1. [Permissions](<01_Permissions.md>)
2. [Deploy a model serving endpoint](<02_Deploy_a_model_serving_endpoint.md>)
3. [Query the endpoint with RequestSource features](<03_Query_the_endpoint_with_RequestSou.md>)
4. [Serve features with a `FeatureSpec`](<04_Serve_features_with_a_FeatureSpec.md>)
