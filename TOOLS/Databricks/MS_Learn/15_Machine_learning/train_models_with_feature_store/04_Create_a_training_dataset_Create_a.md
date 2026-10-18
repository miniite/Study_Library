---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/train_models_with_feature_store/04_Create_a_training_dataset_Create_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Train models with feature tables - Create a training dataset - Create a TrainingSet when lookup keys do not match the primary keys

[← Create a training dataset - Workspace Feature Store](<03_Create_a_training_dataset_Workspac.md>) · [Create a training dataset - Create a TrainingSet containing two features with the same name from different feature tables →](<05_Create_a_training_dataset_Create_a.md>) · section 4/11 of [Train models with feature tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Train models and run batch inference using Databricks Feature Store or the legacy Workspace Feature Store, using FeatureLookup and create\_training\_set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-models-with-feature-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the argument `lookup_key` in the `FeatureLookup` for the column name in the training set. `create_training_set` performs an ordered join between the columns from the training set specified in the `lookup_key` argument using the order in which the primary keys were specified when the feature table was created.

In this example, `recommender_system.customer_features` has the following primary keys: `customer_id`, `dt`.

The `recommender_system.product_features` feature table has primary key `product_id`.

If the `training_df` has the following columns:

- `cid`
- `transaction_dt`
- `product_id`
- `rating`

the following code will create the correct feature lookups for the `TrainingSet`:

#### Feature Engineering in Unity Catalog

```python
feature_lookups = [
    FeatureLookup(
      table_name='ml.recommender_system.customer_features',
      feature_names=['total_purchases_30d', 'total_purchases_7d'],
      lookup_key=['cid', 'transaction_dt']
    ),
    FeatureLookup(
      table_name='ml.recommender_system.product_features',
      feature_names=['category'],
      lookup_key='product_id'
    )
  ]
```

#### Workspace Feature Store

```python
feature_lookups = [
    FeatureLookup(
      table_name='recommender_system.customer_features',
      feature_names=['total_purchases_30d', 'total_purchases_7d'],
      lookup_key=['cid', 'transaction_dt']
    ),
    FeatureLookup(
      table_name='recommender_system.product_features',
      feature_names=['category'],
      lookup_key='product_id'
    )
  ]
```

When `create_training_set` is called, it creates a training dataset by performing a left join, joining the tables `recommender_system.customer_features` and `training_df` using the keys (`customer_id`,`dt`) corresponding to (`cid`,`transaction_dt`), as shown in the following code:

#### Feature Engineering in Unity Catalog

```python
customer_features_df = spark.sql("SELECT * FROM ml.recommender_system.customer_features")
product_features_df = spark.sql("SELECT * FROM ml.recommender_system.product_features")

training_df.join(
  customer_features_df,
  on=[training_df.cid == customer_features_df.customer_id,
      training_df.transaction_dt == customer_features_df.dt],
  how="left"
).join(
  product_features_df,
  on="product_id",
  how="left"
)
```

#### Workspace Feature Store

```python
customer_features_df = spark.sql("SELECT * FROM recommender_system.customer_features")
product_features_df = spark.sql("SELECT * FROM recommender_system.product_features")

training_df.join(
  customer_features_df,
  on=[training_df.cid == customer_features_df.customer_id,
      training_df.transaction_dt == customer_features_df.dt],
  how="left"
).join(
  product_features_df,
  on="product_id",
  how="left"
)
```
