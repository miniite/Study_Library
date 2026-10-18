---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/streams/08_Manage_streams"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a Stream - Manage streams

[← Exclude columns from a Stream](<07_Exclude_columns_from_a_Stream.md>) · [overview ↑](<_index.md>) · section 8/8 of [Set up a Stream](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to set up a Stream, a governed Unity Catalog entity that connects Databricks to an external streaming data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Get a stream

```python
stream = client.get_stream(name="my_catalog.my_schema.my_stream")
```

### List streams

```python
streams = client.list_streams(
    catalog_name="my_catalog",
    schema_name="my_schema",
    max_results=50,
    include_schemas=False,
)
```

Set `include_schemas=True` to include full schema details. Schemas can be large and this might result in a long-running operation. To retrieve schemas individually instead, use `get_stream`.

### Update a stream

Use `update_stream` to change a Stream after creation. Pass `schema_config` to evolve a direct schema, `excluded_columns` to change which columns are dropped, or both. Updating other fields is not supported. Create a new Stream instead.

Updating a Stream restarts its ingestion pipeline so the change takes effect. Ingestion typically resumes within a few minutes.

#### Evolve a direct schema

For a Stream that uses direct schemas, pass a `DirectSchemas` to `schema_config`. Set `payload_schema`, `key_schema`, or both. A side you don't set is left unchanged. Schema registry-backed Streams reject a `schema_config` update and must be evolved through the registry instead.

```python
from databricks.feature_engineering.entities import DirectSchemas, SchemaConfig

stream = client.update_stream(
    name="my_catalog.my_schema.my_stream",
    schema_config=DirectSchemas(
        payload_schema=SchemaConfig(
            json_schema=(
                '{'
                '  "type": "object",'
                '  "properties": {'
                '    "user_id": {"type": "string"},'
                '    "amount": {"type": "number"},'
                '    "event_time": {"type": "string"},'
                '    "channel": {"type": "string"}'
                '  }'
                '}'
            )
        ),
    ),
)
```

Schema updates must be backward-compatible so that the running ingestion pipeline can keep decoding existing records and writing to the ingestion table. Any other changes are rejected.

What's allowed depends on the format:

- **JSON and Protobuf**: add optional fields, remove fields, and widen a field's type (for example, `int` to `bigint`). Protobuf also allows reordering fields.
- **Avro**: allows only widening `int` to `long` and removing a trailing field whose bytes no later field reads. To evolve an Avro schema more freely, use a schema registry-backed stream instead.

Adding fields grows the ingestion table's decoded `key` and `value` structs. Rows written before the update keep their original shape, and the added fields read as `NULL` for those earlier rows. Removals and type changes take effect only for records ingested after the update.

#### Change excluded columns

Pass the complete new set of column paths to `excluded_columns`, which replaces the existing set. Pass an empty list (`[]`) to clear all exclusions. For details on this behavior, see  [Exclude columns from a Stream](#exclude-columns-from-a-stream).

```python
stream = client.update_stream(
    name="my_catalog.my_schema.my_stream",
    excluded_columns=["value.user.email", "value.user.ssn"],
)
```

Changing excluded columns is forward-only. Newly excluded columns stop being written (appearing at `NULL`) and newly included ones start being populated going forward, while previously written rows are left as-is. To prevent a new column from ever being ingested:

- **Schema registry**: add the column to `excluded_columns` first and wait for the ingestion pipeline to restart, then register the new schema version in the registry.
- **Direct schemas**: add the column to `schema_config` and to `excluded_columns` in the same `update_stream` call.

### Delete a stream

Deleting a stream also deletes its ingestion pipeline and ingestion table.

Warning

Any models or features that reference the deleted stream will no longer have access to the underlying stream data. Create a copy of the ingestion table before deletion if you need this data but no longer need the stream.

```python
client.delete_stream(name="my_catalog.my_schema.my_stream")
```

## Example notebook

For an end-to-end example that creates a Stream, defines streaming features, and deploys to a serving endpoint, see the following notebook:

#### Streaming Feature Views quickstart notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/streaming-declarative-features-quickstart.html)
