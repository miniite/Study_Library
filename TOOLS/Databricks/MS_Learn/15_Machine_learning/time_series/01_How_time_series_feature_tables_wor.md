---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/time_series/01_How_time_series_feature_tables_wor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/time-series"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Point-in-time feature joins - How time series feature tables work

[← overview](<_index.md>) · [Publish time series tables to online stores →](<02_Publish_time_series_tables_to_onli.md>) · section 1/6 of [Point-in-time feature joins](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Use time series feature tables in Databricks Feature Store for point-in-time correct training datasets that prevent data leakage from future feature values.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/time-series](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/time-series); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Suppose you have the following feature tables. This data is taken from the [example notebook](#example).

The tables contain sensor data measuring the temperature, relative humidity, ambient light, and carbon dioxide in a room. The ground truth table indicates if a person was present in the room. Each of the tables has a primary key ('room') and a timestamp key ('ts'). For simplicity, only data for a single value of the primary key ('0') is shown.

![example feature table data](<../../_media/feature_tables_aa7bd0_6f7bef.png>)

The following figure illustrates how the timestamp key is used to ensure point-in-time correctness in a training dataset. Feature values are matched based on the primary key (not shown in the diagram) and the timestamp key, using an AS OF join. The AS OF join ensures that the most recent value of the feature at the time of the timestamp is used in the training set.

![how point in time works](<../../_media/point_in_time_diagram_cc74e6_b54727.png>)

As shown in the figure, the training dataset includes the latest feature values for each sensor prior to the timestamp on the observed ground truth.

If you created a training dataset without taking into account the timestamp key, you might have a row with these feature values and observed ground truth:

| temp | rh | light | co2 | ground truth |
| --- | --- | --- | --- | --- |
| 15.8 | 32 | 212 | 630 | 0 |

However, this is not a valid observation for training, because the co2 reading of 630 was taken at 8:52, after the observation of the ground truth at 8:50. The future data is “leaking” into the training set, which will impair the model's performance.

## Requirements

- For Feature Engineering in Unity Catalog: Feature Engineering in Unity Catalog client (any version).
- For Workspace Feature Store (legacy): Feature Store client v0.3.7 and above.

## How to specify time-related keys

To use point-in-time functionality, you must specify time-related keys using the `timeseries_columns` argument (for Feature Engineering in Unity Catalog) or the `timestamp_keys` argument (for Workspace Feature Store). This indicates that feature table rows should be joined by matching the most recent value for a particular primary key that is not later than the value of the `timestamps_keys` column, instead of joining based on an exact time match.

If you do not use `timeseries_columns` or `timestamp_keys`, and only designate a time series column as a primary key column, feature store does not apply point-in-time logic to the time series column during joins. Instead, it matches only rows with an exact time match instead of matching all rows prior to the timestamp.

## Create a time series feature table in Unity Catalog

In Unity Catalog, any table with a [`TIMESERIES`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-constraint) primary key is a time series feature table. To create a time series feature table, see [Create a feature table in Unity Catalog](<../feature_tables_uc/_index.md>). The following examples illustrate the different types of time series tables.
