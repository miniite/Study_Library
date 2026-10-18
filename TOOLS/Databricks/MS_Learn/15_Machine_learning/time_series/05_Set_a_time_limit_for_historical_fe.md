---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/time_series/05_Set_a_time_limit_for_historical_fe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/time-series"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Point-in-time feature joins - Set a time limit for historical feature values

[← Create a training set with a time series feature table](<04_Create_a_training_set_with_a_time.md>) · [Score models with time series feature tables →](<06_Score_models_with_time_series_feat.md>) · section 5/6 of [Point-in-time feature joins](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Use time series feature tables in Databricks Feature Store for point-in-time correct training datasets that prevent data leakage from future feature values.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/time-series](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/time-series); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With Feature Store client v0.13.0 or above, or any version of Feature Engineering in Unity Catalog client, you can exclude feature values with older timestamps from the training set. To do so, use the parameter `lookback_window` in the `FeatureLookup`.

The data type of `lookback_window` must be `datetime.timedelta`, and the default value is `None` (all feature values are used, regardless of age).

For example, the following code excludes any feature values that are more than 7 days old:

### Feature Engineering in Unity Catalog

```python
from datetime import timedelta

feature_lookups = [
  FeatureLookup(
    table_name="ml.ads_team.user_features",
    feature_names=["purchases_30d", "is_free_trial_active"],
    lookup_key="u_id",
    timestamp_lookup_key="ad_impression_ts",
    lookback_window=timedelta(days=7)
  )
]
```

### Workspace Feature Store

```python
from datetime import timedelta

feature_lookups = [
  FeatureLookup(
    table_name="ads_team.user_features",
    feature_names=["purchases_30d", "is_free_trial_active"],
    lookup_key="u_id",
    timestamp_lookup_key="ad_impression_ts",
    lookback_window=timedelta(days=7)
  )
]
```

When you call `create_training_set` with the above `FeatureLookup`, it automatically performs the point-in-time join and excludes feature values older than 7 days.

The lookback window is applied during training and batch inference. During online inference, the latest feature value is always used, regardless of the lookback window.
