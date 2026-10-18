---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/automl_covariate_forecast"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-covariate-forecast"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AutoML: Improve forecasting with covariates (external regressors)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-covariate-forecast)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use covariates, also known as external regressors, to improve AutoML forecasting models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-covariate-forecast](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-covariate-forecast); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows you how to use covariates, also known as external regressors, to improve AutoML forecasting models.

Covariates are additional variables outside the target time series that can improve forecasting models. For example, if you're forecasting hotel occupancy rates, knowing if it's the weekend could help predict customer behavior.

In this example, you:

1. Create a randomized time-series dataset.
2. Perform basic feature engineering work.
3. Store the dataset as a `FeatureStore` table.
4. Use the `FeatureStore` as covariates in an AutoML forecasting experiment.

## Create the data

This example uses randomly generated time series data for hotel occupancy rates in January 2024. Then, use AutoML to predict the `occupancy_rate` for the first day of February 2024.

Run the following code to generate the sample data.

```python
df = spark.sql("""SELECT explode(sequence(to_date('2024-01-01'), to_date('2024-01-31'), interval 1 day)) as date, rand() as occupancy_rate FROM (SELECT 1 as id) tmp ORDER BY date""")
display(df)
```

## Feature engineering

Use the sample dataset to feature engineer a feature called `is_weekend` that a binary classifier of whether or not a `date` is a weekend.

```python
from pyspark.sql.functions import dayofweek, when

def compute_hotel_weekend_features(df):
  ''' is_weekend feature computation code returns a DataFrame with 'date' as primary key'''
  return df.select("date").withColumn(
      "is_weekend",
      when(dayofweek("date").isin( 1, 2, 3, 4, 5), 0) # Weekday
      .when(dayofweek("date").isin(6, 7), 1) # Weekend
  )
hotel_weekend_feature_df = compute_hotel_weekend_features(df)
```

## Create the Feature Store

To use covariates on AutoML, you must use a [Feature Store](<feature_store/_index.md>) to join one or more covariate feature tables with the primary training data in AutoML.

Store the data frame `hotel_weather_feature_df` as a Feature Store.

```python
from databricks.feature_engineering import FeatureEngineeringClient
fe = FeatureEngineeringClient()

hotel_weekend_feature_table = fe.create_table(
  name='ml.default.hotel_weekend_features', # change to desired location
  primary_keys=['date'],
  df=hotel_weekend_feature_df,
  description='Hotel is_weekend features table'
)
```

Note

This example uses the Python `FeatureEngineeringClient` to create and write tables. However, you can also use SQL or DeltaLiveTables to write and create tables. See [Feature tables in Unity Catalog](<feature_tables_uc/_index.md>) for more options.

## Configure the AutoML experiment

Use the `feature_store_lookups` parameter to pass the Feature Store to AutoML. `feature_store_lookups` contains a dictionary with two fields: `table_name` and `lookup_key`.

```python
hotel_weekend_feature_lookup = {
  "table_name": "ml.default.hotel_weekend_features", # change to location set above
  "lookup_key": ["date"]
}
feature_lookups = [hotel_weekend_feature_lookup]
```

Note

`feature_store_lookups` can contain multiple feature table lookups.

## Run the AutoML experiment

Use the following code to pass the `features_lookups` to an AutoML experiment API call.

```python
from databricks import automl
summary = automl.forecast(dataset=df, target_col="occupancy_rate", time_col="date", frequency="d", horizon=1, timeout_minutes=30, identity_col=None, feature_store_lookups=feature_lookups)
```

## Additional resources

- [AutoML Python API reference](<automl_api_reference/_index.md>)
- [Feature tables in Unity Catalog](<feature_tables_uc/_index.md>)
