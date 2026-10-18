---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/04_Feature_View_API_delete_feature"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Feature View API - `delete_feature()`

[← Feature View API - `create_feature()`](<03_Feature_View_API_create_feature.md>) · [Feature View API - Auto-generated names →](<05_Feature_View_API_Auto_generated_na.md>) · section 4/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Deletes a feature from Unity Catalog by its fully qualified name.

```python
FeatureEngineeringClient.delete_feature(
    full_name: str,  # Required: '<catalog>.<schema>.<feature_name>'
) -> None
```

```python
fe.delete_feature(full_name="main.store.amount_sum_rolling_7d")
```

Before deleting a feature, remove or update any models or feature specs that reference it. A feature can't be deleted while it still has materialized features. Delete the materialized features first, then delete the feature. See [How to delete a materialized feature](<../materialized_features/_index.md>).
