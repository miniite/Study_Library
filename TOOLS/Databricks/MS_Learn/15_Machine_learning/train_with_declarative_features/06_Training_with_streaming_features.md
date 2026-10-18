---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/train_with_declarative_features/06_Training_with_streaming_features"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-with-declarative-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Train models with Feature Views - Training with streaming features

[← Custom UDF dependencies](<05_Custom_UDF_dependencies.md>) · [overview ↑](<_index.md>) · section 6/6 of [Train models with Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Train machine learning models with Databricks Feature Views, using create\_training\_set for point-in-time correct feature computation and automatic lookup.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-with-declarative-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-with-declarative-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you define a [Stream](<../streams/_index.md>), Databricks manages an ingestion pipeline that writes stream data into a Delta table. `create_training_set` reads from this ingestion table and performs point-in-time joins against your labeled DataFrame, just like batch features from a `DeltaTableSource`. For details on ingestion configuration, backfill, and deduplication, see  [Ingestion and backfill](<../streams/06_Ingestion_and_backfill.md#ingestion-and-backfill>).

### Example

```python
from databricks.feature_engineering import FeatureEngineeringClient
from databricks.feature_engineering.entities import (
    StreamSource,
    Feature,
    AggregationFunction,
    Sum,
    RollingWindow,
)
from datetime import timedelta

fe = FeatureEngineeringClient()

# Define a streaming feature
stream_source = StreamSource(full_name="my_catalog.my_schema.my_stream")

streaming_feature = Feature(
    name="user_purchase_sum",
    source=stream_source,
    entity=["value.user_id"],
    timeseries_column="value.event_time",
    function=AggregationFunction(
        operator=Sum(input="value.amount"),
        time_window=RollingWindow(window_duration=timedelta(hours=1)),
    ),
)

# Create training set — reads from the ingestion table
# labeled_df must contain "user_id", "event_time", and label columns.
# Entity and timeseries columns use leaf node names (not value. prefixes).
training_set = fe.create_training_set(
    df=labeled_df,
    features=[streaming_feature],
    label="is_fraud",
)

training_df = training_set.load_df()
```

### Mixing batch and streaming features

Batch and streaming features can be used together in the same training set and model. At serving time, batch features are looked up from offline or online stores, and streaming features are looked up from online stores.

```python
training_set = fe.create_training_set(
    df=labeled_df,
    features=[batch_feature, streaming_feature],
    label="is_fraud",
)
```

The model logged with `log_model()` performs feature lookups from the online store and configures the model signature for both source types.

### What reaches the raw model at serving time

The Feature Store model wrapper filters columns before passing them to the raw model:

| Column type | Reaches inner model? |
| --- | --- |
| Explicit feature outputs (`ColumnSelection`, aggregation) | Yes |
| `RequestSource` columns declared as features | Yes |
| Entity columns (lookup keys) | No (unless explicitly declared as a feature) |
| Timeseries columns | No (unless explicitly declared as a feature) |
