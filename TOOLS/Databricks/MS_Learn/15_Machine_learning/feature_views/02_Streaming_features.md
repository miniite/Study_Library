---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views/02_Streaming_features"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views - Streaming features

[← Requirements + Quickstart example](<01_Requirements_Quickstart_example.md>) · [Model training and inference →](<03_Model_training_and_inference.md>) · section 2/6 of [Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Define and compute features using Databricks Feature Views with time-windowed aggregations, column selections, and request-time data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use streaming features when feature values must update continuously instead of on a batch schedule. Streaming and batch features use the same `Feature` constructors, aggregation functions, and training and serving workflows.

Streaming features do not materialize to an offline store. For training and batch inference, Databricks calculates feature values from the source.

Streaming features have the following requirements:

- You must provide an `online_config`. Streaming features do not support `offline_config`.
- You cannot combine streaming and batch features in one `materialize_features` call. Make a separate call for each trigger type.
- You can use `transformation_sql` only with `StreamSource`, not `DeltaTableSource`.
- Streaming materialization processes only records that arrive after the pipeline starts and does not backfill historical records. Rolling-window aggregates return complete results only after the first full window of data arrives.

### Choosing a streaming feature source

Choose a source based on your freshness requirements and existing ingestion setup:

- Use a `StreamSource` when sub-second freshness is the priority. `StreamSource` features provide a p99 end-to-end latency of 200 milliseconds. First [set up a Stream](<../streams/_index.md>), then reference it using a `StreamSource`. Stream sources support Kafka as input and automatically maintain an ingestion Delta table as a historical copy of the data for training.
- Use a `DeltaTableSource` when you already have a low-latency ingestion path into a Delta table. Expect freshness on the order of tens of seconds.
- Use Zerobus to populate a `DeltaTableSource` when you do not already have a low-latency ingestion path. Zerobus ingestion takes on the order of tens of seconds, so expect sub-minute feature freshness.

### Define a streaming feature using a StreamSource

A `StreamSource` references a Stream by its three-part name (`catalog.schema.stream_name`). A Stream is not a Unity Catalog securable object, but it is scoped to a Unity Catalog schema and access is governed by the Stream's ingestion table. Column references in entity, timeseries, and function definitions must be prefixed with `value.` or `key.` to indicate which part of the Kafka message to read. Nested fields are supported using dot notation (for example, `value.user.address.city`).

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

client = FeatureEngineeringClient()

stream_source = StreamSource(
    full_name="my_catalog.my_schema.my_stream",
)

feature = Feature(
    name="user_purchase_sum",
    source=stream_source,
    entity=["value.user_id"],
    timeseries_column="value.event_time",
    function=AggregationFunction(
        operator=Sum(input="value.amount"),
        time_window=RollingWindow(window_duration=timedelta(hours=1)),
    ),
)
```

### Define a streaming feature using a DeltaTableSource

To materialize a feature defined on a `DeltaTableSource` as a streaming feature, pass `StreamingMode` as the trigger to `materialize_features`. The feature definition uses the same APIs as a batch feature backed by a `DeltaTableSource`. Delta table sources support aggregation and column selection features.

The source Delta table must have [change data feed](<../../21_Tables/change_data_feed/_index.md>) (CDF) enabled by setting `delta.enableChangeDataFeed=true`.

The following example defines and materializes an aggregation feature with a Delta table source.

```python
from databricks.feature_engineering import FeatureEngineeringClient
from databricks.feature_engineering.entities import (
    DeltaTableSource,
    AggregationFunction,
    OnlineStoreConfig,
    Sum,
    RollingWindow,
    StreamingMode,
)
from datetime import timedelta

client = FeatureEngineeringClient()

source = DeltaTableSource(
    catalog_name="my_catalog",
    schema_name="my_schema",
    table_name="transactions",
)

feature = client.create_feature(
    catalog_name="my_catalog",
    schema_name="my_schema",
    name="user_purchase_sum",
    source=source,
    entity=["user_id"],
    timeseries_column="event_time",
    function=AggregationFunction(
        operator=Sum(input="amount"),
        time_window=RollingWindow(window_duration=timedelta(hours=1)),
    ),
)

online_config = OnlineStoreConfig(
    catalog_name="my_catalog",
    schema_name="my_schema",
    table_name_prefix="streaming_features",
    online_store_name="my_online_store",
)

client.materialize_features(
    features=[feature],
    online_config=online_config,
    trigger=StreamingMode(),
)
```

### Use a Delta table populated by Zerobus

A Delta table populated by [Zerobus](https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-overview) can serve as a streaming feature source. Zerobus does not set `delta.enableChangeDataFeed=true` automatically. You must set this property manually on the target Delta table before using it as a streaming feature source.

### Filter conditions on streaming sources

Use `filter_condition` to filter rows before aggregation for either a `StreamSource` or `DeltaTableSource`.

```python
stream_source = StreamSource(
    full_name="my_catalog.my_schema.my_stream",
    filter_condition="value.event_type = 'purchase'",
)
```

### Transform a StreamSource

`transformation_sql` applies a Spark SQL projection before aggregation or column selection, using dot-prefixed references to the `key` and `value` structs. It supports only row-wise expressions. For the full list of supported and unsupported operations, see [Supported `transformation_sql` expressions](<../feature_views_api_reference/_index.md>).

When you set `transformation_sql`, you must also provide `dataframe_schema`: the Spark `StructType` JSON of the projected output. Rather than writing this schema by hand, you can also derive it by running the same projection against the Stream's [ingestion table](<../streams/06_Ingestion_and_backfill.md#ingestion-table-schema>), which exposes the `key` and `value` structs. By specifying `LIMIT 0`, the `SELECT` statement returns the schema without reading any data:

```python
from databricks.feature_engineering.entities import StreamSource

transformation_sql = (
    "value.amount * value.conversion_rate AS converted_amount, "
    "struct(value.user_id AS user_id, value.event_time AS time) AS event"
)

ingestion_table = "my_catalog.my_schema.events_ingestion"
dataframe_schema = spark.sql(
    f"SELECT {transformation_sql} FROM {ingestion_table} LIMIT 0"
).schema.json()

stream_source = StreamSource(
    full_name="my_catalog.my_schema.my_stream",
    transformation_sql=transformation_sql,
    dataframe_schema=dataframe_schema,
)
```

### Column selection from streaming sources

[`ColumnSelection`](<../feature_views_api_reference/06_Feature_View_API_Supported_functio.md#columnselection-pass-through>) features pass through the latest value from the source for each entity key without aggregation. At training time, feature values respect point-in-time accuracy.

Column selection features do not have a TTL. To remove a selected value from the online store, the source must emit a null value for the selected column.

```python
from databricks.feature_engineering.entities import ColumnSelection

passenger_count = Feature(
    name="passenger_count",
    source=stream_source,
    entity=["value.user_id"],
    timeseries_column="value.event_time",
    function=ColumnSelection(column="value.passenger_count"),
)
```

### Access nested fields from a StreamSource

For a `StreamSource`, you can access nested JSON fields using dot notation (for example, `value.nested_field.amount`). At serving time, the request payload and response use leaf node names (for example, `amount` instead of `value.amount`). Leaf node names must be unique across all entity, timeseries, and feature names within a model or Feature Spec, because the serving endpoint uses leaf names to route values.

### Time windows for streaming features

Streaming features support `RollingWindow` and `SawtoothWindow` for aggregations. Both keep feature values fresh in real time; they differ in the lookback length each computes efficiently. `TumblingWindow` and `SlidingWindow` are designed for batch computation over fixed historical intervals and can't be used with streaming sources.

- Use a [`RollingWindow`](<../feature_views_api_reference/_index.md>) for short lookback windows. `RollingWindow` features compute feature data based on data from the Stream ensuring sub-second precision for when data enters and leaves the window. The feature aggregation value is built from the stream itself in real time and stored locally. Materialization must have run for a full `window_duration` before the window is completely filled. RollingWindow cannot scale as well as sawtooth to window lengths of months or years.
- Use a [`SawtoothWindow`](<../feature_views_api_reference/_index.md>) for long lookback windows. `SawtoothWindow` features read the two most recent days of data from the Stream, and augment this leading edge with batch data from the Stream's ingestion table. This lets Databricks quickly initialize long-window streaming features, provided the ingestion table already contains data covering at least the full window duration. A `SawtoothWindow` is ready to serve about two days after materialization begins. Its `window_duration` must be greater than two days (the enforced minimum), and it supports the `Sum`, `Avg`, `Count`, `Min`, `Max`, `First`, `Last`, `VarPop`, `VarSamp`, `StddevPop`, and `StddevSamp` aggregation functions.

Databricks recommends a `SawtoothWindow` for feature durations longer than 7 days. For windows longer than two days and up to seven days, decide whether you value the fixed-length precision of a `RollingWindow` or the faster production readiness of a `SawtoothWindow`.

The following example defines a 30-day streaming feature with a sawtooth window over a `StreamSource`.

```python
from databricks.feature_engineering.entities import (
    StreamSource, Feature, AggregationFunction, Sum, SawtoothWindow,
)
from datetime import timedelta

stream_source = StreamSource(full_name="my_catalog.my_schema.my_stream")

user_spend_30d = Feature(
    name="user_spend_30d",
    source=stream_source,
    entity=["value.user_id"],
    timeseries_column="value.event_time",
    function=AggregationFunction(
        operator=Sum(input="value.amount"),
        time_window=SawtoothWindow(window_duration=timedelta(days=30)),
    ),
)
```

### Streaming features example notebook

#### Streaming Feature Views quickstart notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/streaming-declarative-features-quickstart.html)
