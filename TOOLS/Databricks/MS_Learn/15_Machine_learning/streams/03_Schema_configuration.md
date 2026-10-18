---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/streams/03_Schema_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a Stream - Schema configuration

[← Apache Kafka](<02_Apache_Kafka.md>) · [Schema registry →](<04_Schema_registry.md>) · section 3/8 of [Set up a Stream](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to set up a Stream, a governed Unity Catalog entity that connects Databricks to an external streaming data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Define the structure of message keys and values so that ingestion and feature definitions can read individual fields. For Kafka sources, `payload_schema` corresponds to the Kafka message value (the `value` in Kafka's key-value model) and `key_schema` corresponds to the Kafka message key. At least one of `payload_schema` or `key_schema` must be provided.

Each `SchemaConfig` accepts one of three formats, matching how the source serializes its messages: `json_schema`, `avro_schema`, or `proto_schema`. If no schema is provided for a key or payload, it is treated as a simple string.

The code examples in this section use schemas declared inline with `DirectSchemas`, where the schema is provided as a string. To manage schemas using an external schema registry see [Schema registry](#schema-registry) for details.

### JSON schema

Provide a [JSON Schema](https://json-schema.org/) string to `json_schema`.

```python
schema_config = DirectSchemas(
    payload_schema=SchemaConfig(
        json_schema=(
            '{'
            '  "type": "object",'
            '  "properties": {'
            '    "user_id": {"type": "string"},'
            '    "amount": {"type": "number"},'
            '    "event_time": {"type": "string"}'
            '  }'
            '}'
        )
    ),
    key_schema=SchemaConfig(
        json_schema='{"type": "string"}'
    ),
)
```

### Avro schema

Provide an [Avro schema](https://avro.apache.org/docs/current/specification/) string to `avro_schema`. Avro logical types are supported, including `timestamp-millis`, `date`, and `decimal`.

```python
schema_config = DirectSchemas(
    payload_schema=SchemaConfig(
        avro_schema=(
            '{'
            '  "type": "record",'
            '  "name": "Event",'
            '  "fields": ['
            '    {"name": "user_id", "type": "string"},'
            '    {"name": "amount", "type": "double"},'
            '    {"name": "event_time",'
            '     "type": {"type": "long", "logicalType": "timestamp-millis"}}'
            '  ]'
            '}'
        )
    ),
)
```

### Protobuf schema

Provide a `ProtoSchemaSpec` to `proto_schema` with the [Protocol Buffers](https://protobuf.dev/programming-guides/proto3/) `.proto` source text and the payload message name. Import `ProtoSchemaSpec` from `databricks.feature_engineering.entities`.

`message_name` must be the fully-qualified message name, including the `package` declared in the `.proto` text (for example, `com.example.Event`, not `Event`). Both proto2 and proto3 syntax are supported.

`google.protobuf.Timestamp` and the scalar wrapper types (`StringValue`, `Int32Value`, and so on) are supported, and their imports are resolved automatically. Other well-known types, such as `Duration`, `Struct`, and `Any`, are rejected; encode those values as a supported scalar or message instead. The `fixed32` and `fixed64` scalar types and `map` with non-string keys are also not supported.

```python
from databricks.feature_engineering.entities import ProtoSchemaSpec

schema_config = DirectSchemas(
    payload_schema=SchemaConfig(
        proto_schema=ProtoSchemaSpec(
            schema_text=(
                'syntax = "proto3";\n'
                'package com.example;\n'
                'import "google/protobuf/timestamp.proto";\n'
                'message Event {\n'
                '  string user_id = 1;\n'
                '  double amount = 2;\n'
                '  google.protobuf.Timestamp event_time = 3;\n'
                '}'
            ),
            message_name="com.example.Event",
        )
    ),
)
```

### Decoding data using schemas

Databricks decodes each message with Spark's [`from_json`](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/from_json), [`from_avro`](<../../06_Data_guides/avro_dataframe/_index.md>), and [`from_protobuf`](<../../06_Data_guides/protocol_buffers/_index.md>) functions. The following behaviors apply whether you declare the schema inline or resolve it from a schema registry:

- **Malformed records.** Decoding uses the `PERMISSIVE` mode, so a record that does not match its schema decodes to a null value instead of failing the stream.
- **Avro unions.** A union of multiple record types decodes to a struct with one field per record type, each named after its Avro record.
- **Protobuf types.** Unsigned integers decode to a wider signed type (for example, `uint32` to `BIGINT` and `uint64` to `DECIMAL(20,0)`), enum fields decode to their string name, and scalar wrapper types (for example, `StringValue` and `Int32Value`) decode to a nullable column of the wrapped type.
