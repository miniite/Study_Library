---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/streams/05_Filter_records_by_type"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a Stream - Filter records by type

[← Schema registry](<04_Schema_registry.md>) · [Ingestion and backfill →](<06_Ingestion_and_backfill.md>) · section 5/8 of [Set up a Stream](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to set up a Stream, a governed Unity Catalog entity that connects Databricks to an external streaming data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Stream decodes each record using a single key and value schema (if provided), whether you specify them directly or use a schema registry. Because a topic can carry more than one type of record and Streams can subscribe to multiple topics, use `record_type_filter` to select which records from the topic belong to this Stream.

Provide a SQL expression that references decoded fields with dot notation, for example `value.event_type = 'transaction'`. Records that don't match the filter are ignored. They aren't written to the ingestion table and aren't used in materialization. To create a Stream for other record types, create a separate Stream with a different `record_type_filter`.

```python
stream = client.create_stream(
    name="my_catalog.my_schema.my_stream",
    # ...source, connection, schema, and ingestion config...
    record_type_filter="value.event_type = 'transaction'",
)
```

Even without `record_type_filter`, decoding never fails the Stream. A record that doesn't match the configured schema is [decoded permissively](#decoding-data-using-schemas). The records decode in one of the following ways:

- Into a row with `NULL` values for the fields that the schema expects but the record omits (JSON, Avro, and Protobuf).
- Into a row holding values that belong to a different record type (Avro and Protobuf only).

To identify whether a row in the ingestion table belongs to the expected record type, use one of the following checks:

- Check that a field equals an expected value, for example `value.event_type = 'transaction'` (preferred for Avro and Protobuf).
- Check that a field is non-`NULL`, for example `value.activity_id IS NOT NULL`.

Using `record_type_filter` with separate Streams is recommended when the schemas differ substantially between record types on the topic or you want to govern access to each record type independently. To maintain costs, Databricks recommends that you keep a small number of Streams, since each Stream has a separate ingestion pipeline and ingestion table. Each Stream also uses separate compute at materialization time. You can use feature-specific filters for materialization.

`record_type_filter` is different from a feature's `filter_condition`. `record_type_filter` is set on the Stream and controls which records are ingested and available to all features using the Stream as a source, whereas `filter_condition` is set on an individual feature and filters rows before aggregation. See [Filter conditions on streaming sources](<../feature_views/02_Streaming_features.md#filter-conditions-on-streaming-sources>) for more details on `filter_condition`.
