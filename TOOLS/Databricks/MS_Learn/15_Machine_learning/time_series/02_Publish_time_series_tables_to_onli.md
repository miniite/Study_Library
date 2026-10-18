---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/time_series/02_Publish_time_series_tables_to_onli"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/time-series"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Point-in-time feature joins - Publish time series tables to online stores

[← How time series feature tables work](<01_How_time_series_feature_tables_wor.md>) · [Update a time series feature table →](<03_Update_a_time_series_feature_table.md>) · section 2/6 of [Point-in-time feature joins](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Use time series feature tables in Databricks Feature Store for point-in-time correct training datasets that prevent data leakage from future feature values.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/time-series](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/time-series); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When working with feature tables that contain timestamp data, you need to consider whether to designate the timestamp column as a `timeseries_column` or treat it as a regular column, depending on your online serving requirements.

### Timestamp columns marked **with** time series designation

Use `timeseries_column` when you need point-in-time correctness for training datasets and want to look up the most recent feature values as of a specific timestamp in online applications. A time series feature table must have one timestamp key and cannot have any partition columns. The timestamp key column must be of `TimestampType` or `DateType`.

Databricks recommends that time series feature tables have no more than two primary key columns to ensure performant writes and lookups.

#### FeatureEngineeringClient API

```python
fe = FeatureEngineeringClient()

# Create a time series table for point-in-time joins
fe.create_table(
    name="catalog.schema.user_behavior_features",
    primary_keys=["user_id", "event_timestamp"],
    timeseries_columns="event_timestamp",  # Enables point-in-time logic
    df=features_df # DataFrame must contain primary keys and time series columns
)
```

#### SQL API

```sql
-- Create table with time series constraint for point-in-time joins
CREATE TABLE catalog.schema.user_behavior_features (
    user_id STRING NOT NULL,
    event_timestamp TIMESTAMP NOT NULL,  -- part of primary key and designated as TIMESERIES
    purchase_amount DOUBLE,
    page_views_last_hour INT,
    CONSTRAINT pk_user_behavior PRIMARY KEY (user_id, event_timestamp TIMESERIES)
) USING DELTA
TBLPROPERTIES (
    'delta.enableChangeDataFeed' = 'true'
);
```

Important

If a feature table has a `DATE` or `TIMESTAMP` column as a primary key that is not declared as a timeseries column using `timeseries_columns`, you cannot use the table with `create_feature_spec()`, `create_training_set()`, or `publish_table()`. These APIs require that all `DATE` and `TIMESTAMP` primary key columns are declared as timeseries columns.

If your use case requires a date or timestamp value as a plain lookup key (exact-match semantics, no point-in-time logic), change the column type to `STRING` instead.
