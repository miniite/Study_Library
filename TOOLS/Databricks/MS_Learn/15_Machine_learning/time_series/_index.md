---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/time_series"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/time-series"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Point-in-time feature joins

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/time-series)

<!-- explainer:start -->
> **From Microsoft Learn** - Use time series feature tables in Databricks Feature Store for point-in-time correct training datasets that prevent data leakage from future feature values.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/time-series](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/time-series); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Point-in-time correctness creates a training dataset that reflects feature values as of the time each label observation was recorded. This is important to prevent *data leakage*, which occurs when you use feature values for model training that were not available at the time the label was recorded. This type of error can be hard to detect and can negatively affect the model's performance.

Time series feature tables include a timestamp key column that ensures that each row in the training dataset represents the latest known feature values as of the row's timestamp. You should use time series feature tables whenever feature values change over time, for example with time series data, event-based data, or time-aggregated data.

The following diagram shows how the timestamp key is used. The feature value recorded for each timestamp is the latest value before that timestamp, indicated by the outlined orange circle. If no values have been recorded, the feature value is null. For more details, see [How time series feature tables work](#how-it-works).

![Feature values arriving at different times.](<../../_media/point_in_time_overview_442106_a4f7b1.png>)

Note

- With Databricks Runtime 13.3 LTS and above, any Delta table in Unity Catalog with primary keys and timestamp keys can be used as a time series feature table.
- For better performance in point-in-time lookups, Databricks recommends liquid clustering (`databricks-feature-engineering` 0.6.0 and above) on time series tables. See [Use liquid clustering for tables](<../../21_Tables/clustering/_index.md>) and [Data skipping](<../../21_Tables/data_skipping.md>).
- Point-in-time lookup functionality is sometimes referred to as “time travel”. The point-in-time functionality in Databricks Feature Store is not related to [Delta Lake time travel](<../../21_Tables/history/_index.md>).

## Sections (read in order)

1. [How time series feature tables work](<01_How_time_series_feature_tables_wor.md>)
2. [Publish time series tables to online stores](<02_Publish_time_series_tables_to_onli.md>)
3. [Update a time series feature table](<03_Update_a_time_series_feature_table.md>)
4. [Create a training set with a time series feature table](<04_Create_a_training_set_with_a_time.md>)
5. [Set a time limit for historical feature values](<05_Set_a_time_limit_for_historical_fe.md>)
6. [Score models with time series feature tables](<06_Score_models_with_time_series_feat.md>)
