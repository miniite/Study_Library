---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/18_DataStreamReader_options_Pub_Sub"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataStreamReader options - Pub/Sub

[← DataStreamReader options - Kafka](<17_DataStreamReader_options_Kafka.md>) · [DataStreamReader options - Pulsar →](<19_DataStreamReader_options_Pulsar.md>) · section 18/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use these options with `spark.readStream.format("pubsub")` to subscribe to Google Pub/Sub. The options `subscriptionId`, `topicId`, and `projectId` are required.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `subscriptionId` | None | Any string | Required. The Pub/Sub subscription ID. The connector creates the subscription if it does not exist. |
| `topicId` | None | Any string | Required. The Pub/Sub topic ID. |
| `projectId` | None | Any string | Required. The Google Cloud project ID. |
| `numFetchPartitions` | Half the number of executors available at stream initialization | Positive integers | The number of parallel Spark tasks that fetch rows from the subscription. |
| `maxBytesPerTrigger` | None | Positive integers | A soft limit on the number of bytes to process per micro-batch. |
| `maxRecordsPerFetch` | `1000` | Positive integers | The number of rows to fetch per task before processing. |
| `maxFetchPeriod` | `10s` | A duration string such as `1s` or `1m` | The time duration for each task to fetch before processing rows. Azure Databricks recommends using the default value. |
| `deleteSubscriptionOnStreamStop` | `false` | `true`, `false` | When `true`, the subscription, from `subscriptionId`, is deleted when the streaming query ends. |
| `serviceCredential` | None | Any string | The name of a Azure Databricks [service credential](<../../06_Data_guides/service_credentials.md>) for authenticating to Pub/Sub. Available in Databricks Runtime 16.1 and above. |
| `clientEmail` | None | An email address string | The email address of the Google Service Account. Required when not using a service credential. |
| `clientId` | None | Any string | The client ID of the Google Service Account. Required when not using a service credential. |
| `privateKey` | None | A private key string | The private key for the Google Service Account. Required when not using a service credential. |
| `privateKeyId` | None | Any string | The private key ID for the Google Service Account. Required when not using a service credential. |

For more information on Pub/Sub, see [Subscribe to Google Pub/Sub](https://learn.microsoft.com/en-us/azure/databricks/connect/streaming/pub-sub).
