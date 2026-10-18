---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_tables_uc/06_Update_a_feature_table_in_Unity_Ca"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature tables in Unity Catalog - Update a feature table in Unity Catalog

[← Use an existing view in Unity Catalog as a feature table](<05_Use_an_existing_view_in_Unity_Cata.md>) · [Use tags with feature tables and features in Unity Catalog →](<07_Use_tags_with_feature_tables_and_f.md>) · section 6/8 of [Feature tables in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Create and work with feature tables in Unity Catalog. Update, browse, and govern feature tables using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can update a feature table in Unity Catalog by adding new features or by modifying specific rows based on the primary key.

The following feature table metadata should not be updated:

- Primary key.
- Partition key.
- Name or data type of an existing feature.

Altering them will cause downstream pipelines that use features for training and serving models to break.

### Add new features to an existing feature table in Unity Catalog

You can add new features to an existing feature table in one of two ways:

- Update the existing feature computation function and run `write_table` with the returned DataFrame. This updates the feature table schema and merges new feature values based on the primary key.
- Create a new feature computation function to calculate the new feature values. The DataFrame returned by this new computation function must contain the feature tables' primary and partition keys (if defined). Run `write_table` with the DataFrame to write the new features to the existing feature table using the same primary key.

### Update only specific rows in a feature table

Use `mode = "merge"` in `write_table`. Rows whose primary key does not exist in the DataFrame sent in the `write_table` call remain unchanged.

```python
from databricks.feature_engineering import FeatureEngineeringClient
fe = FeatureEngineeringClient()
fe.write_table(
  name='ml.recommender_system.customer_features',
  df = customer_features_df,
  mode = 'merge'
)
```

### Schedule a job to update a feature table

To ensure that features in feature tables always have the most recent values, Databricks recommends that you create a job that runs a notebook to update your feature table on a regular basis, such as every day. If you already have a non-scheduled job created, you can convert it to a scheduled job to ensure the feature values are always up-to-date. See [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>).

Code to update a feature table uses `mode='merge'`, as shown in the following example.

```python
from databricks.feature_engineering import FeatureEngineeringClient
fe = FeatureEngineeringClient()

customer_features_df = compute_customer_features(data)

fe.write_table(
  df=customer_features_df,
  name='ml.recommender_system.customer_features',
  mode='merge'
)
```

### Store past values of daily features

Define a feature table with a composite primary key. Include the date in the primary key. For example, for a feature table `customer_features`, you might use a composite primary key (`date`, `customer_id`) and partition key `date` for efficient reads.

Databricks recommends that you enable [liquid clustering](<../../21_Tables/clustering/_index.md>) on the table for efficient reads. If you do not use liquid clustering, set the date column as a partition key for better read performance.

#### Databricks SQL

```sql
CREATE TABLE ml.recommender_system.customer_features (
  customer_id int NOT NULL,
  `date` date NOT NULL,
  feat1 long,
  feat2 varchar(100),
  CONSTRAINT customer_features_pk PRIMARY KEY (`date`, customer_id)
)
-- If you are not using liquid clustering, uncomment the following line.
-- PARTITIONED BY (`date`)
COMMENT "Customer features";
```

#### Python

```python
from databricks.feature_engineering import FeatureEngineeringClient
fe = FeatureEngineeringClient()
fe.create_table(
  name='ml.recommender_system.customer_features',
  primary_keys=['date', 'customer_id'],
  # If you are not using liquid clustering, uncomment the following line.
  # partition_columns=['date'],
  schema=customer_features_df.schema,
  description='Customer features'
)
```

You can then create code to read from the feature table filtering `date` to the time period of interest.

You can also create a [time series feature table](<../time_series/_index.md>) which enables point-in-time lookups when you use `create_training_set` or `score_batch`. See [Create a feature table in Unity Catalog](#create-feature-table).

To keep the feature table up to date, set up a regularly scheduled job to write features or stream new feature values into the feature table.

### Create a streaming feature computation pipeline to update features

To create a streaming feature computation pipeline, pass a streaming `DataFrame` as an argument to `write_table`. This method returns a `StreamingQuery` object.

```python
def compute_additional_customer_features(data):
  ''' Returns Streaming DataFrame
  '''
  pass

from databricks.feature_engineering import FeatureEngineeringClient
fe = FeatureEngineeringClient()

customer_transactions = spark.readStream.table("prod.events.customer_transactions")
stream_df = compute_additional_customer_features(customer_transactions)

fe.write_table(
  df=stream_df,
  name='ml.recommender_system.customer_features',
  mode='merge'
)
```

## Read from a feature table in Unity Catalog

Use `read_table` to read feature values.

```python
from databricks.feature_engineering import FeatureEngineeringClient
fe = FeatureEngineeringClient()
customer_features_df = fe.read_table(
  name='ml.recommender_system.customer_features',
)
```

## Search and browse feature tables in Unity Catalog

Use the Features UI to search for or browse feature tables in Unity Catalog.

1. Click ![Feature Store Icon](<../../_media/feature_store_icon_b6950a_14a15f.png>) **Features** in the sidebar to display the Features UI.
2. Select catalog with the catalog selector to view all of the available feature tables in that catalog. In the search box, enter all or part of the name of a feature table, a feature, or a comment. You can also enter all or part of the [key or value of a tag](#feature-table-tags). Search text is case-insensitive.

   ![Feature search example](<../../_media/feature_search_example_uc_b08dc6_c1d734.png>)

## Get metadata of feature tables in Unity Catalog

Use `get_table` to get feature table metadata.

```python
from databricks.feature_engineering import FeatureEngineeringClient
fe = FeatureEngineeringClient()
ft = fe.get_table(name="ml.recommender_system.user_feature_table")
print(ft.features)
```
