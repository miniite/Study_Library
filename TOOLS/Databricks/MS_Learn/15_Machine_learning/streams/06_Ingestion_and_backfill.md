---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/streams/06_Ingestion_and_backfill"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a Stream - Ingestion and backfill

[← Filter records by type](<05_Filter_records_by_type.md>) · [Exclude columns from a Stream →](<07_Exclude_columns_from_a_Stream.md>) · section 6/8 of [Set up a Stream](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to set up a Stream, a governed Unity Catalog entity that connects Databricks to an external streaming data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `ingestion_config` parameter configures how stream data is captured and stored for training and serving.

Access to a Stream is governed by the ingestion table:

- `SELECT` on the ingestion table grants read access to the Stream.
- `MANAGE` on the ingestion table grants delete access.

For more information on table privileges, see [Table](<../../27_Unity_Catalog/securable_objects/05_Table.md#table>) and [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>).

### Ingestion pipeline

When a stream is created, Databricks starts a managed ingestion pipeline that continuously reads messages from the source stream and writes them into a Delta table (the ingestion table). The pipeline starts from the latest position in the source and runs continuously, capturing only new messages that arrive after the stream is created. This ingestion table is used for [training with streaming features](<../train_with_declarative_features/06_Training_with_streaming_features.md#training-with-streaming-features>). When a stream is deleted, its ingestion pipeline and ingestion table are also deleted.

### Ingestion destination

The `ingestion_destination` specifies the three-part Delta table name where stream data is written.

```python
ingestion_config = IngestionConfig(
    ingestion_destination=IngestionDestination(
        delta_table_name="my_catalog.my_schema.events_ingestion"
    ),
)
```

#### Ingestion table schema

The ingestion table contains the message data along with metadata columns. The common columns are present for every source; the `kafka_*` columns are present only for a Kafka stream.

| Column | Type | Source | Description |
| --- | --- | --- | --- |
| `key` | Varies (from `key_schema`) | Common | The message key, structured according to the schema you provided. |
| `value` | Varies (from `payload_schema`) | Common | The message value (payload), structured according to the schema you provided. |
| `stream_record_timestamp` | `TIMESTAMP` | Common | The record timestamp. For forward-fill data, this is the source ingest timestamp. For backfill data, this is customer-supplied. |
| `record_source` | `STRING` | Common | Either `"stream"` (forward-fill from the live stream) or `"backfill"` (from the backfill source). |
| `kafka_topic` | `STRING` | Kafka | The Kafka topic the record was consumed from. |
| `kafka_partition` | `INT` | Kafka | The Kafka partition the record was consumed from. |
| `kafka_offset` | `LONG` | Kafka | The Kafka offset of the record within its partition. |

### Backfill source

Because the forward-fill pipeline starts from the latest position in the source, it does not capture messages that existed before the stream was created. To provide historical data coverage for training, configure an optional backfill source.

When a backfill source is configured, Databricks runs a one-time `MERGE INTO` job that copies backfill rows into the ingestion table with `record_source="backfill"`. The MERGE runs only after the overlap checker confirms that the backfill source and the forward-fill stream have overlapping timestamps (see [Overlap between backfill and live stream data](#overlap-between-backfill-and-live-stream-data)). If the overlap condition is not met within 2 days, the MERGE runs anyway to avoid blocking indefinitely.

The backfill table must include a `stream_record_timestamp` column of type `TIMESTAMP` in UTC timezone. Other metadata columns are passed through if present on the backfill source, or set to `NULL` otherwise. For Kafka, these are `kafka_topic`, `kafka_partition`, and `kafka_offset`.

```python
from databricks.feature_engineering.entities import StreamBackfillSource

ingestion_config = IngestionConfig(
    ingestion_destination=IngestionDestination(
        delta_table_name="my_catalog.my_schema.events_ingestion"
    ),
    backfill_source=StreamBackfillSource(
        delta_table_name="my_catalog.my_schema.historical_events"
    ),
)
```

#### Overlap between backfill and live stream data

Before running a MERGE between backfill and the ingestion table, an overlap check compares timestamps on the two tables:

- **Backfill max**: The maximum `stream_record_timestamp` in the backfill source.
- **Ingestion min**: The minimum `stream_record_timestamp` of rows (`record_source="stream"`) in the ingestion table.

The MERGE proceeds when the backfill's latest timestamp exceeds the ingestion table's earliest timestamp by at least 1 hour. This overlap ensures there are no gaps in the ingestion table. If the overlap condition is not met within 2 days, the MERGE runs anyway to avoid blocking indefinitely.

Because the ingestion pipeline starts from the latest position in the source, it only captures messages arriving after the stream is created. Your backfill source must contain data that extends into the ingestion time range — not just up to the stream creation time.

For example, if you create a stream at 3:00 PM, the forward-fill pipeline begins reading messages from 3:00 PM onward. Your backfill source must include data with timestamps through at least 4:00 PM (1 hour past the forward-fill start) to satisfy the overlap check. This means you should update your backfill table after 4:00 pm to ensure ingestion table has no gaps.

### Deduplication

Use `deduplication_columns` to specify column paths for identifying duplicate rows during ingestion between backfill and forward-fill stream data. Use dot notation for nested fields (for example, `"value.user_id"`).

Choose deduplication columns based on your data:

- If each record in your stream contains a unique identifier (for example, `value.transaction_id`), use that column for deduplication.
- If your backfill source includes `kafka_partition` and `kafka_offset` columns, use those to uniquely identify each record.
- If no deduplication columns are specified, the default deduplication key is the full combination of `key`, `value`, and `stream_record_timestamp`. This is not recommended as this strict criteria matching can easily lead to duplicates.

```python
ingestion_config = IngestionConfig(
    ingestion_destination=IngestionDestination(
        delta_table_name="my_catalog.my_schema.events_ingestion"
    ),
    deduplication_columns=["value.transaction_id"],
)
```

### Cost attribution

Set `tags` and `budget_policy_id` on the `IngestionConfig` to attribute the cost of the Stream's managed ingestion. Azure Databricks applies them to the ingestion Lakeflow pipeline and its forward-fill and backfill jobs when the Stream is created.

For an example, the tag limits, and how to query the attributed spend, see [Attribute costs with tags and serverless usage policies](<../cost_management/_index.md>).
