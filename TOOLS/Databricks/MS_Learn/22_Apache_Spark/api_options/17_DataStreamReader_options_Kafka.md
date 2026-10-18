---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/17_DataStreamReader_options_Kafka"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataStreamReader options - Kafka

[← DataStreamReader options - Delta Lake](<16_DataStreamReader_options_Delta_Lak.md>) · [DataStreamReader options - Pub/Sub →](<18_DataStreamReader_options_Pub_Sub.md>) · section 17/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use these options with either `spark.readStream.format("kafka")` or `spark.read.format("kafka")`:

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `assign` | None | A JSON string such as `{"topicA":[0,1],"topicB":[2,4]}` | The specific partitions to consume. You must specify exactly one of the `subscribe`, `subscribePattern`, or `assign` options. |
| `failOnDataLoss` | `true` | `true`, `false` | Whether to fail the query if data might have been lost, for example, due to deleted topics or offset truncation. Set to `false` to skip missing data and continue. Databricks estimates conservatively whether data might have been lost. However, this might cause false alarms. |
| `fetchoffset.numretries` | `3` | Positive integers or `0` | The number of retries when fetching Kafka offsets fails. |
| `fetchoffset.retryintervalms` | `1000` | Positive integers or `0` | The interval in milliseconds between offset fetch retries. |
| `groupIdPrefix` | `spark-kafka-source` (streaming), `spark-kafka-relation` (batch) | Any string | The customized prefix to use for the auto-generated Kafka consumer group ID. If `kafka.group.id` is explicitly set, the connector ignores this option. |
| `kafka.group.id` | None | Any string | The Kafka consumer group ID to use when reading. Use with caution: queries sharing the same group ID interfere with each other and might read only partial data. This can occur when running concurrent batch and streaming workloads, or when restarting queries quickly. If set, `groupIdPrefix` is ignored. To minimize issues, set the Kafka consumer configuration `session.timeout.ms` to a small value. |
| `includeHeaders` | `false` | `true`, `false` | Whether to include Kafka message headers as a column in the output. |
| `kafkaconsumer.polltimeoutms` | None | Positive integers | The timeout in milliseconds for the Kafka consumer `poll()` call. |
| `kafka.bootstrap.servers` | None | A comma-separated list of `host:port` strings | A comma-separated list of host:port addresses for Kafka brokers. Sets the Kafka client's `bootstrap.servers` property. If you find there is no data from Kafka, check this broker address list for incorrect addresses. If the broker address list is incorrect, there might not be any errors. Kafka clients assume the brokers will be available eventually and retry forever when they receive network errors. |
| `maxRecordsPerPartition` | None | Positive integers | The maximum number of records for each Spark partition. When set, the connector splits Kafka partitions so that each Spark partition reads at most this many records. You can also use this option with `minPartitions`. When both options are set, Spark uses whichever option results in more partitions. |
| `minPartitions` | None | Positive integers | The minimum number of Spark partitions to read from Kafka. When set, the connector splits large Kafka partitions to increase parallelism. When not set, Spark creates one partition for each Kafka topic-partition. Useful for handling data skew or peak loads. This option reinitializes Kafka consumers for each trigger, which might affect performance with SSL. |
| `startingOffsets` | `latest` (streaming), `earliest` (batch) | `earliest`, `latest`, or a JSON offset string | The offset that the query begins the read from. In the JSON string, `-1` is the latest offset. `-2` is the earliest offset. For example: `{"topicA":{"0":23,"1":-2}}`. For streaming queries, this option only applies when a new query starts. Resumed queries always use the checkpoint. During a query, new partitions start reading at the earliest offset. For batch queries, `latest` is not allowed. |
| `startingOffsetsByTimestamp` | None | A JSON timestamp string such as `{"topicA":{"0":1000,"1":2000}}` | A list of starting offsets for each partition, specified as timestamps in milliseconds. When no offset exists for a timestamp, query behavior is determined by `startingOffsetsByTimestampStrategy`. For streaming queries, this option only applies when a new query starts. Resumed queries always use the checkpoint. During a query, new partitions start reading at the earliest offset. |
| `startingOffsetsByTimestampStrategy` | `error` | `error`, `latest` | The strategy to use when no offset is found for a timestamp specified in `startingOffsetsByTimestamp` or `startingTimestamp`. `error` raises an exception. `latest` uses the latest available offset. |
| `startingTimestamp` | None | Positive integers or `0` | The global starting timestamp in milliseconds that applies to all partitions. When no offset exists for the timestamp, behavior is controlled by `startingOffsetsByTimestampStrategy`. |
| `subscribe` | None | A comma-separated list of topic names | The topics to subscribe to. You must specify exactly one of the `subscribe`, `subscribePattern`, or `assign` options. |
| `subscribePattern` | None | A Java regex string | The pattern used to subscribe to topics. You must specify exactly one of the `subscribe`, `subscribePattern`, or `assign` options. For example, `topic.*`. |

The following options apply only to streaming reads with `spark.readStream.format("kafka")`:

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `bytesEstimateWindowLength` | `300s` | Duration strings such as `10m` or `600s` | The time window used to estimate remaining bytes for the `estimatedTotalBytesBehindLatest` metric. See [Retrieve Kafka metrics](https://learn.microsoft.com/en-us/azure/databricks/connect/streaming/kafka/#metrics). |
| `maxOffsetsPerTrigger` | None | Positive integers | The maximum number of offsets to process per trigger interval. Offsets are distributed proportionally across topic partitions. |
| `maxTriggerDelay` | `15m` | Duration strings such as `10m` or `600s` | The maximum time to wait for `minOffsetsPerTrigger` to accumulate before triggering. |
| `minOffsetsPerTrigger` | None | Positive integers | The minimum number of offsets to accumulate before triggering a micro-batch. When `maxTriggerDelay` is reached, the micro-batch runs regardless. |

For offset options that apply only to batch reads with `spark.read.format("kafka")`, see [DataFrameReader Kafka options](#batch-reader-kafka).

#### Authentication

Databricks recommends using a Unity Catalog service credential to authenticate to cloud-managed Kafka services (AWS MSK, Azure Event Hubs, or Google Cloud Managed Kafka).

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `databricks.serviceCredential` | None | Any string | The name of a Unity Catalog [service credential](<../../06_Data_guides/service_credentials.md>) for authenticating to cloud-managed Kafka services. Available in Databricks Runtime 16.1 and above. |
| `databricks.serviceCredential.scope` | None | Any string | The OAuth scope for the service credential. Set this only when Azure Databricks cannot automatically infer the scope for your Kafka service. |

When a service credential is not available, use SASL/SSL options (passed through as `kafka.*` properties). When you use a service credential, you don't need to specify `kafka.sasl.mechanism`, `kafka.sasl.jaas.config`, or `kafka.security.protocol`.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `kafka.security.protocol` | None | A security protocol string, such as `SASL_SSL`, `SSL`, `PLAINTEXT` | The security protocol for broker communication. |
| `kafka.sasl.mechanism` | None | A SASL mechanism string, such as `PLAIN`, `SCRAM-SHA-256`, `SCRAM-SHA-512`, `OAUTHBEARER`, `AWS_MSK_IAM` | The SASL mechanism. |
| `kafka.sasl.jaas.config` | None | A JAAS configuration string | The JAAS login configuration string. |
| `kafka.sasl.login.callback.handler.class` | None | A fully qualified class name | The fully qualified class name of a login callback handler for SASL authentication. |
| `kafka.sasl.client.callback.handler.class` | None | A fully qualified class name | The fully qualified class name of a client callback handler for SASL authentication. |
| `kafka.ssl.truststore.location` | None | A file path string | The path to the SSL trust store file. |
| `kafka.ssl.truststore.password` | None | Any string | The password for the SSL trust store file. |
| `kafka.ssl.keystore.location` | None | A file path string | The path to the SSL key store file. |
| `kafka.ssl.keystore.password` | None | Any string | The password for the SSL key store file. |

For complete authentication setup instructions, see [Authentication](https://learn.microsoft.com/en-us/azure/databricks/connect/streaming/kafka/authentication).
