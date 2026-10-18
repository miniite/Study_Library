---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/materialized_features/08_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialize Feature Views - Limitations

[← Background resource cleanup](<07_Background_resource_cleanup.md>) · [overview ↑](<_index.md>) · section 8/8 of [Materialize Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Materialize Databricks Feature Views to offline Delta tables or online stores so they can be reused for model training, batch scoring, and online serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Batch features

- Batch materialization pipelines run as serverless Lakeflow pipelines.
- Batch rolling window features cannot be materialized, except for the online-only `Last` special case described in [Materialize freshness-bounded latest values](#last-rolling-window-materialization). For offline training or batch inference, rolling window features are computed from the source data for each point-in-time lookup.
- `ColumnSelection` features can only be materialized to online stores.
- `RequestSource`, `FeatureViewSource`, and `CustomUDF` features cannot be materialized. See [On-demand features and materialization](#on-demand-materialization).
- Materialized features can only be deleted in the workspace in which they were created.
- Only the user who created a materialized feature can delete it, regardless of Unity Catalog privileges on the feature or its parent schema.
- For materialized aggregation features, the online materialized feature cannot be deleted directly. Delete the paired offline materialized feature, and the change propagates to both.
- For materialized aggregation features created before April 20, 2026, the materialization pipeline continues producing new feature values until all materialized features in the pipeline have been deleted, which triggers resource cleanup. To create an updated pipeline that supports per-feature delete, delete and re-materialize the feature.
- For materialized `ColumnSelection` features, the materialization pipeline continues producing new feature values until all materialized features in the pipeline have been deleted, which triggers resource cleanup.

### Streaming features

- Streaming features can only be materialized to online stores. Offline materialization is not needed because streaming features at training time are designed to be recomputed from historic events per data point to provide millisecond-level accuracy.
- Streaming features cannot be mixed with batch features in a single `materialize_features` call.
- `compute_features` does not support streaming features.
- The workspace must be in a region that supports Lakebase instances.
- Kafka messages can use JSON, Avro, or Protobuf. For schema requirements and schema registry limitations, see [Schema registry](<../streams/04_Schema_registry.md#schema-registry>).
- Only `RollingWindow` and `SawtoothWindow` are supported for streaming aggregation features. `TumblingWindow` and `SlidingWindow` should be used with batch features. See [Time windows for streaming features](<../feature_views/02_Streaming_features.md#time-windows-for-streaming-features>).
- Only `Count`, `Avg`, `Sum`, `StddevPop`, `Max`, `Min`, `First`, `Last`, `FirstN`, `LastN`, `FirstDistinct`, and `LastDistinct` aggregation functions are supported for streaming features.
- Column selection features from streaming sources do not handle out-of-order messages. The latest event on the Kafka stream is shown, even if the timeseries column value is earlier than a previously received event.
- Streaming pipelines are restarted twice a week. Each restart can cause processing delays and startup times of up to 1 minute. Excluding restarts, the p99 freshness is 200ms.
- Feature backfill for materialization is not supported. When a feature is materialized, it calculates from that point forward. Newly created aggregations in the online store are inaccurate until their time window has passed.
- Only [Databricks Online Feature Store](<../online_feature_store/_index.md>) is supported.
- Streaming materialization pipelines run as serverless Lakeflow pipelines.
