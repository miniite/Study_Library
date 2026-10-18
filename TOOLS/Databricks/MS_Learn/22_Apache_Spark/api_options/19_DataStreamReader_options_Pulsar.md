---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/19_DataStreamReader_options_Pulsar"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataStreamReader options - Pulsar

[← DataStreamReader options - Pub/Sub](<18_DataStreamReader_options_Pub_Sub.md>) · [DataFrameWriter options →](<20_DataFrameWriter_options.md>) · section 19/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 19/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use these options with `spark.readStream.format("pulsar")` to stream from Apache Pulsar. Available in Databricks Runtime 14.1 and above.

The following options are required. You must specify exactly one of `topic`, `topics`, or `topicsPattern`.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `service.url` | None | A Pulsar service URL string | The Pulsar `serviceURL` for the Pulsar service, for example `pulsar://broker.example.com:6650`. |
| `topic` | None | Any string | A single topic name to consume. |
| `topics` | None | A comma-separated list of topic names | A comma-separated list of topic names to consume. |
| `topicsPattern` | None | A Java regex string | A Java regex string to match topic names. |

The following options are also supported:

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `admin.url` | None | A URL string | The Pulsar admin service HTTP URL. Required when `maxBytesPerTrigger` is set. |
| `allowDifferentTopicSchemas` | `false` | `true`, `false` | If multiple topics with different schemas are read, use this option to turn off automatic schema-based topic value deserialization. Only the raw values are returned when this is `true`. |
| `failOnDataLoss` | `true` | `true`, `false` | Whether to fail the query when data is lost. For example, data loss might occur when topics are deleted or messages expire due to retention policy. |
| `maxBytesPerTrigger` | None | Positive integers | A soft limit on the number of bytes to process per micro-batch. Requires `admin.url`. |
| `pollTimeoutMs` | `120000` | Positive integers | The timeout for reading messages from Pulsar in milliseconds. |
| `predefinedSubscription` | None | Any string | The predefined subscription name used by the connector to track Spark application progress. |
| `startingOffsets` | `latest` | `latest`, `earliest`, or a JSON offset string | Where to start reading from. |
| `subscriptionPrefix` | None | Any string | The prefix used by the connector to generate a random subscription to track Spark application progress. |
| `waitingForNonExistedTopic` | `false` | `true`, `false` | Whether the connector waits until the desired topics are created. |

You can specify additional Pulsar client, admin, and reader configurations using the following option patterns:

| Pattern | Configuration options |
| --- | --- |
| `pulsar.admin.*` | [Pulsar admin configuration](https://pulsar.apache.org/docs/2.10.x/admin-api-overview/) |
| `pulsar.client.*` | [Pulsar client configuration](https://pulsar.apache.org/docs/2.11.x/client-libraries-java/#client), including authentication options such as `pulsar.client.authPluginClassName` and `pulsar.client.authParams`. |
| `pulsar.reader.*` | [Pulsar reader configuration](https://pulsar.apache.org/docs/2.11.x/client-libraries-java/#configure-reader) |

For more information on Pulsar client and admin authentication options, see [Authentication](#stream-reader-pulsar-auth).

#### Authentication

Azure Databricks supports truststore and keystore authentication to Pulsar. Azure Databricks recommends using secrets to store authentication details. See [Secret management](<../../26_Security_compliance/secrets/_index.md>).

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `pulsar.client.authPluginClassName` | None | A fully qualified class name | The fully qualified class name of the authentication plugin. For example, `org.apache.pulsar.client.impl.auth.AuthenticationTls`. |
| `pulsar.client.authParams` | None | A credential string | Authentication credentials passed to the authentication plugin as a string. For example, `tlsCertFile:/path/to/my-role.cert.pem,tlsKeyFile:/path/to/my-role.key-pk8.pem`. |
| `pulsar.client.useKeyStoreTls` | `false` | `true`, `false` | When `true`, enables KeyStore-based TLS configuration instead of PEM-format files. |
| `pulsar.client.tlsTrustStoreType` | None | Any string | The format of the TLS trust store file. For example, `JKS`. |
| `pulsar.client.tlsTrustStorePath` | None | A file path string | The path to the TLS trust store file containing trusted CA certificates. Required when `pulsar.client.useKeyStoreTls` is `true`. |
| `pulsar.client.tlsTrustStorePassword` | None | Any string | The password for the TLS trust store file. |

If the stream uses a `PulsarAdmin`, you can also set the following options:

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `pulsar.admin.authPluginClassName` | None | A fully qualified class name | The fully qualified class name of the authentication plugin for the Pulsar admin client. |
| `pulsar.admin.authParams` | None | A credential string | Authentication credentials for the Pulsar admin client authentication plugin. |
| `pulsar.admin.useTls` | None | `true`, `false` | Whether to use TLS for the Pulsar admin client connection. |
| `pulsar.admin.tlsAllowInsecureConnection` | None | `true`, `false` | Whether to allow insecure TLS connections for the Pulsar admin client. |
| `pulsar.admin.tlsTrustCertsFilePath` | None | A file path string | Path to the trusted TLS certificate file for the Pulsar admin client. |
| `pulsar.admin.useKeyStoreTls` | None | `true`, `false` | Whether to use KeyStore-based TLS for the Pulsar admin client. |
| `pulsar.admin.tlsTrustStoreType` | None | Any string | The format of the TLS trust store for the Pulsar admin client. For example, `JKS`. |
| `pulsar.admin.tlsTrustStorePath` | None | A file path string | Path to the TLS trust store file for the Pulsar admin client. Required when `pulsar.admin.useKeyStoreTls` is `true`. |
| `pulsar.admin.tlsTrustStorePassword` | None | Any string | Password for the Pulsar admin client TLS trust store. |

For authentication examples, see [Authenticate to Pulsar](https://learn.microsoft.com/en-us/azure/databricks/connect/streaming/pulsar#auth).
