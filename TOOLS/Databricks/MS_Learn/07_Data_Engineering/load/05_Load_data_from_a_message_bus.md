---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/load/05_Load_data_from_a_message_bus"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/load"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load data in pipelines - Load data from a message bus

[← Load files from cloud object storage](<04_Load_files_from_cloud_object_stora.md>) · [Load data from external systems →](<06_Load_data_from_external_systems.md>) · section 5/9 of [Load data in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Load data into Lakeflow pipelines from cloud object storage, message buses, databases, and custom Python sources, using Auto Loader and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/load](https://learn.microsoft.com/en-us/azure/databricks/ldp/load); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can configure pipelines to ingest data from message buses. Databricks recommends using streaming tables with continuous execution and enhanced autoscaling to provide the most efficient ingestion for low-latency loading from message buses. For more information, see [Optimize Lakeflow pipeline cluster utilization with autoscaling](<../auto_scaling.md>).

For example, the following code configures a streaming table to ingest data from Kafka using the [read\_kafka](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_kafka) function.

### Python

```python
from pyspark import pipelines as dp

@dp.table
def kafka_raw():
  return (
    spark.readStream
      .format("kafka")
      .option("kafka.bootstrap.servers", "kafka_server:9092")
      .option("subscribe", "topic1")
      .load()
  )
```

### SQL

```sql
CREATE OR REFRESH STREAMING TABLE kafka_raw AS
  SELECT *
  FROM STREAM read_kafka(
    bootstrapServers => 'kafka_server:9092',
    subscribe => 'topic1'
  );
```

### Ingest from Google Pub/Sub

The following example creates a streaming table that reads from a Google Pub/Sub topic using the [read\_pubsub](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_pubsub) function.

#### Python

```python
@dp.table
def pubsub_raw():
  auth_options = {
    "clientId": client_id,
    "clientEmail": client_email,
    "privateKey": private_key,
    "privateKeyId": private_key_id
  }
  return (
    spark.readStream
      .format("pubsub")
      .option("subscriptionId", "my-subscription")
      .option("topicId", "my-topic")
      .option("projectId", "my-project")
      .options(auth_options)
      .load()
  )
```

#### SQL

```sql
CREATE OR REFRESH STREAMING TABLE pubsub_raw
AS SELECT * FROM STREAM read_pubsub(
  subscriptionId => 'my-subscription',
  projectId => 'my-project',
  topicId => 'my-topic',
  clientEmail => secret('pubsub-scope', 'clientEmail'),
  clientId => secret('pubsub-scope', 'clientId'),
  privateKeyId => secret('pubsub-scope', 'privateKeyId'),
  privateKey => secret('pubsub-scope', 'privateKey')
);
```

Databricks recommends using secrets when providing authorization options. See [Configure access to Pub/Sub](https://learn.microsoft.com/en-us/azure/databricks/connect/streaming/pub-sub#access) for all authentication options.

To ingest from other message bus sources, see:

- Kinesis: [read\_kinesis](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_kinesis)
- Pulsar: [read\_pulsar](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_pulsar)

## Load data from Azure Event Hubs

Azure Event Hubs is a data streaming service that provides an Apache Kafka compatible interface. You can use the Structured Streaming Kafka connector, included in the pipeline runtime, to load messages from Azure Event Hubs. To learn more about loading and processing messages from Azure Event Hubs, see [Use Azure Event Hubs as a pipeline data source](<../event_hubs.md>).
