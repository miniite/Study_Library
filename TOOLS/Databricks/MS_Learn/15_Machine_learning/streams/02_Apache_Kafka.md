---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/streams/02_Apache_Kafka"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a Stream - Apache Kafka

[← Requirements + Create a stream](<01_Requirements_Create_a_stream.md>) · [Schema configuration →](<03_Schema_configuration.md>) · section 2/8 of [Set up a Stream](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to set up a Stream, a governed Unity Catalog entity that connects Databricks to an external streaming data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To stream from Apache Kafka, use `KafkaStreamConfig` as the source config and a Unity Catalog connection for authentication. See [Streaming on serverless compute](<../../18_Compute/streaming/_index.md>) and [Connect to Apache Kafka](https://learn.microsoft.com/en-us/azure/databricks/connect/streaming/kafka/) for Kafka connectivity.

```python
from databricks.feature_engineering import FeatureEngineeringClient
from databricks.feature_engineering.entities import (
    KafkaStreamConfig,
    KafkaSubscriptionMode,
    StreamConnectionConfig,
    DirectSchemas,
    SchemaConfig,
    IngestionConfig,
    IngestionDestination,
    StreamBackfillSource,
)

client = FeatureEngineeringClient()

stream = client.create_stream(
    name="my_catalog.my_schema.my_stream",
    source_config=KafkaStreamConfig(
        subscription_mode=KafkaSubscriptionMode(subscribe="events-topic"),
    ),
    connection_config=StreamConnectionConfig(
        uc_connection_name="my-kafka-connection"
    ),
    schema_config=DirectSchemas(
        payload_schema=SchemaConfig(
            json_schema=(
                '{'
                '  "type": "object",'
                '  "properties": {'
                '    "transaction_id": {"type": "string"},'
                '    "user_id": {"type": "string"},'
                '    "amount": {"type": "number"},'
                '    "event_time": {"type": "string", "format": "date-time"}'
                '  }'
                '}'
            )
        ),
    ),
    ingestion_config=IngestionConfig(
        ingestion_destination=IngestionDestination(
            delta_table_name="my_catalog.my_schema.events_ingestion"
        ),
    ),
)
```

### Kafka subscription modes

The subscription mode specifies how the Stream selects Kafka topics to consume from. Three modes are supported:

| Mode | Description | Example |
| --- | --- | --- |
| `subscribe` | Comma-separated list of topic names | `KafkaSubscriptionMode(subscribe="topic1,topic2")` |
| `subscribe_pattern` | Java regex pattern matching topic names | `KafkaSubscriptionMode(subscribe_pattern="events-.*")` |
| `assign` | JSON specifying topic-partition assignments | `KafkaSubscriptionMode(assign='{"my-topic": [0, 1, 2]}')` |

### Kafka authentication

#### Unity Catalog connection (recommended)

Use a Unity Catalog connection to authenticate to your Kafka cluster. This is the recommended approach for managed authentication. To create a connection, see  [Create a connection](<../../06_Data_guides/uc_connections.md#create-a-connection>). The Stream's creator must have `USE CONNECTION` on the connection. Any user materializing features with the Stream as a source must also have `USE CONNECTION` on the connection.

```python
connection_config = StreamConnectionConfig(
    uc_connection_name="my-kafka-connection"
)
```

The connection supports both IAM (service credential) and SASL authentication.

#### IAM (service credential)

Authenticate with a Unity Catalog service credential, for example to connect to Amazon MSK with IAM. To create a service credential, see [Create service credentials](<../../06_Data_guides/service_credentials.md>). Set the service credential name with the `credential` option:

```sql
CREATE CONNECTION IF NOT EXISTS `my-kafka-connection`
TYPE KAFKA
OPTIONS (
    bootstrap_servers '<bootstrap_servers>',
    credential '<service_credential>'
)
```

In addition to `USE CONNECTION` on the connection, identities that use the service credential need `ACCESS` on it. Grant `ACCESS` on the referenced service credential to the Stream's creator and to any identity that materializes features with the Stream. See [Grant permissions to use a service credential to access an external cloud service](<../../06_Data_guides/manage_service_credentials.md#access-cloud-service>).

#### SASL

SASL authentication uses a username and password. Set `sasl_mechanism` to one of the following:

- `PLAIN`
- `SCRAM-SHA-256`
- `SCRAM-SHA-512`

Provide the credentials with the `user` and `password` options. The connection stores these credentials securely.

The following example uses SASL/SCRAM. For SASL/PLAIN, set `sasl_mechanism` to `PLAIN`.

```sql
CREATE CONNECTION IF NOT EXISTS `my-kafka-connection`
TYPE KAFKA
OPTIONS (
    bootstrap_servers '<bootstrap_servers>',
    sasl_mechanism 'SCRAM-SHA-512',
    user '<username>',
    password '<password>'
)
```

#### Direct mTLS

For direct mTLS authentication, provide keystore and truststore files stored on a Unity Catalog volume, with passwords referenced through Databricks secret scopes. For more information on SSL authentication with Kafka, see [Use SSL to connect Azure Databricks to Kafka](https://learn.microsoft.com/en-us/azure/databricks/connect/streaming/kafka/authentication#ssl).

```python
from databricks.feature_engineering.entities import (
    DirectMtlsConfig,
    MtlsConfig,
    SecretScopeReference,
)

connection_config = DirectMtlsConfig(
    bootstrap_servers="broker1:9092,broker2:9092",
    mtls_config=MtlsConfig(
        keystore_location="/Volumes/my_catalog/my_schema/my_volume/keystore.jks",
        keystore_password_ref=SecretScopeReference(
            scope="my_scope", key="keystore_password"
        ),
        key_password_ref=SecretScopeReference(
            scope="my_scope", key="key_password"
        ),
        truststore_location="/Volumes/my_catalog/my_schema/my_volume/truststore.jks",
        truststore_password_ref=SecretScopeReference(
            scope="my_scope", key="truststore_password"
        ),
    ),
)
```
