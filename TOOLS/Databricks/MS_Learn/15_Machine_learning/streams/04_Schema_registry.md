---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/streams/04_Schema_registry"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a Stream - Schema registry

[← Schema configuration](<03_Schema_configuration.md>) · [Filter records by type →](<05_Filter_records_by_type.md>) · section 4/8 of [Set up a Stream](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to set up a Stream, a governed Unity Catalog entity that connects Databricks to an external streaming data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Schema registries store and version schemas that streaming producers and consumers use, enforcing compatibility rules as those schemas evolve. When an external schema registry is configured, Feature Store reads the schema from the registry and uses it to decode the streaming message. You do not declare the schema inline on the Stream when using a schema registry.

Schema registry support has the following limitations:

- Supported for Kafka streams only.
- Only [Confluent Schema Registry](https://docs.confluent.io/platform/current/schema-registry/index.html) is supported
- Only the [Avro](https://avro.apache.org/docs/current/specification/) and [Protobuf](https://protobuf.dev/programming-guides/proto3/) formats are supported. To read JSON messages, declare the schema inline instead. See [JSON schema](#json-schema).
- Each Stream is connected to exactly one [Confluent subject](https://docs.confluent.io/platform/current/schema-registry/fundamentals/serdes-develop/index.html#subject-name-strategy) for the message value, and one for the message key (if provided). Stream topics containing multiple schema records is not a supported configuration. If your Stream connects to topics that contain multiple schemas, records that do not match the schema for the specified subject are [decoded as null](#decoding-data-using-schemas).

### Connect to a schema registry

Provide the registry connection details as options on the Kafka Unity Catalog connection, and store the registry API secret in a Databricks [secret scope](<../../26_Security_compliance/secrets/_index.md>). The Stream's run-as identity must have `READ` permission on the secret scope, because the ingestion pipeline reads the secret at runtime. For how to create and configure a connection, see  [Create a connection](<../../06_Data_guides/uc_connections.md#create-a-connection>).

Add the `schema_registry_url`, `schema_registry_api_key`, and `schema_registry_api_secret` options to the [connection used for authentication](#kafka-authentication). The following example creates a Kafka connection that authenticates to the broker with a Unity Catalog service credential and to the registry with an API key:

```sql
CREATE CONNECTION IF NOT EXISTS `my-kafka-connection`
TYPE KAFKA
OPTIONS (
    bootstrap_servers '<bootstrap_servers>',
    credential '<service_credential>',
    schema_registry_url 'https://<registry-host>',
    schema_registry_api_key '<registry_api_key>',
    schema_registry_api_secret secret('<scope>', '<key>')
)
```

Set both the `schema_registry_api_secret` option on the Kafka connection and the [secret scope](<../../26_Security_compliance/secrets/_index.md>) reference on the Stream to the same secret.

### Create a stream that uses a schema registry

Pass a `SchemaRegistryConfig` as the `schema_config`. Reference the registry API secret with `api_secret_ref`, and identify the subject and format with `payload_schema_locator` for the message value, or `key_schema_locator` for the message key. At least one locator must be provided.

Note the differences here compared to the direct schema examples in the [Schema configuration](#schema-configuration) section. When using a schema registry, you do not provide the schema inline on the Stream to `schema_config`. Instead, you specify a `SchemaRegistryConfig` that identifies the schema in the registry.

```python
from databricks.feature_engineering import FeatureEngineeringClient
from databricks.feature_engineering.entities import (
    KafkaStreamConfig,
    KafkaSubscriptionMode,
    StreamConnectionConfig,
    SchemaRegistryConfig,
    SchemaLocator,
    SchemaLocatorConfluentSchema,
    SchemaLocatorFormat,
    SecretScopeReference,
    IngestionConfig,
    IngestionDestination,
)

client = FeatureEngineeringClient()

stream = client.create_stream(
    name="my_catalog.my_schema.my_stream",
    source_config=KafkaStreamConfig(
        subscription_mode=KafkaSubscriptionMode(subscribe="transactions"),
    ),
    connection_config=StreamConnectionConfig(
        uc_connection_name="my-kafka-connection"
    ),
    schema_config=SchemaRegistryConfig(
        api_secret_ref=SecretScopeReference(
            scope="my_scope", key="sr_api_secret"
        ),
        payload_schema_locator=SchemaLocator(
            confluent_schema=SchemaLocatorConfluentSchema(
                subject="transactions-value"
            ),
            format=SchemaLocatorFormat.FORMAT_AVRO,
        ),
    ),
    ingestion_config=IngestionConfig(
        ingestion_destination=IngestionDestination(
            delta_table_name="my_catalog.my_schema.transactions_ingestion"
        ),
    ),
)
```

A Confluent subject is the named scope under which a schema's version history is registered and compatibility is enforced. Set `subject` to the relevant scope's name, which is commonly determined from the [subject name strategy](https://docs.confluent.io/platform/current/schema-registry/fundamentals/serdes-develop/index.html#subject-name-strategy):

- **TopicNameStrategy** (default, derives the subject from the topic name): `<topic>-value` for the value and `<topic>-key` for the key. For example, the value schema for the topic `transactions` uses the subject `transactions-value`.
- **RecordNameStrategy** (derives the subject from the schema's record name, independent of the topic): the fully-qualified record name, such as `com.example.Payment`. This is the record's namespace and name for Avro, or the message's package and name for Protobuf.
- **TopicRecordNameStrategy** (combines the topic and record names): `<topic>-<fully-qualified-record-name>`, such as `transactions-com.example.Payment`.

`format` is required. Set it to `SchemaLocatorFormat.FORMAT_AVRO` or `SchemaLocatorFormat.FORMAT_PROTOBUF` to match how the topic is serialized.

### Schema evolution

The ingestion pipeline resolves the subject's current schema when it starts. When you register a new backward-compatible schema version on the subject in the schema registry, the running pipeline continues to use the version it started with.

For schema registry-backed Streams, the ingestion pipeline restarts automatically every couple of hours. On each restart it picks up the subject's latest schema version, and new or changed fields appear in the ingestion table.

Streams that use direct schemas instead of a schema registry evolve their schema with `update_stream`. See  [Update a stream](#update-a-stream).

For how the pipeline handles records that don't match the schema it is currently using, see [Decoding data using schemas](#decoding-data-using-schemas).
