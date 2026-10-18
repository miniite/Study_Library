---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/15_DataStreamReader_options_Auto_Load"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataStreamReader options - Auto Loader

[← DataStreamReader options - Common](<14_DataStreamReader_options_Common.md>) · [DataStreamReader options - Delta Lake →](<16_DataStreamReader_options_Delta_Lak.md>) · section 15/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use these options with the `cloudFiles` source to configure [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/) for streaming ingestion from cloud storage. Options specific to the `cloudFiles` source are prefixed with `cloudFiles` to keep them in a separate namespace from other [Structured Streaming](<../concepts.md>) source options.

#### Common

The following options apply to all Auto Loader configurations.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `cloudFiles.allowOverwrites` | `false` | `true`, `false` | Whether to allow input directory file changes to overwrite existing data. For configuration caveats, see [Does Auto Loader process the file again when the file gets appended or overwritten?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/faq#process-file-behavior). |
| `cloudFiles.backfillInterval` | None | A duration string such as `1 day` or `1 week` | Auto Loader can trigger asynchronous backfills at a given interval. For more information, see [Trigger regular backfills using cloudFiles.backfillInterval](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/production#trigger-periodic-backfills). Do not use when `cloudFiles.useManagedFileEvents` is set to `true`. |
| `cloudFiles.cleanSource` | `OFF` | `OFF`, `DELETE`, `MOVE` | Whether to automatically delete or move processed files from the input directory. When set to `OFF` (default), no files are deleted. When set to `DELETE` or `MOVE`, Auto Loader deletes or moves files after they are processed. For the retention behavior, cleanup timing, and considerations before enabling this option, see [Clean up processed files with Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/clean-source). *Available in Databricks Runtime 16.4 and above.* |
| `cloudFiles.cleanSource.retentionDuration` | `30 days` | A [CalendarInterval](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/interval-type) string such as `14 days`, `2 weeks`, or `1 month` | Amount of time to wait before processed files become candidates for cleanup with clean source. For the per-mode minimum-duration requirements, see [Clean up processed files with Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/clean-source). *Available in Databricks Runtime 16.4 and above.* |
| `cloudFiles.cleanSource.moveDestination` | None | A cloud storage or Unity Catalog volume path | Path to archive processed files to when `cloudFiles.cleanSource` is set to `MOVE`. For the move location requirements and permissions, see [Clean up processed files with Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/clean-source). *Available in Databricks Runtime 16.4 and above.* |
| `cloudFiles.format` | None (required option) | `avro`, `binaryFile`, `csv`, `json`, `orc`, `parquet`, `text`, `xml` | The [data file format](<../concepts.md>) in the source path. Valid values include:   - `avro`: [Avro files](<../../06_Data_guides/avro.md>) - `binaryFile`: [Binary files](<../../06_Data_guides/binary.md>) - `csv`: [CSV files](<../../06_Data_guides/csv/_index.md>) - `json`: [JSON files](<../../06_Data_guides/json.md>) - `orc`: [ORC files](<../../06_Data_guides/orc.md>) - `parquet`: [Parquet files](<../../06_Data_guides/parquet.md>) - `text`: [TXT files](<../../06_Data_guides/text.md>) - `xml`: [XML files](<../../06_Data_guides/xml/_index.md>) |
| `cloudFiles.includeExistingFiles` | `true` | `true`, `false` | Whether to include existing files in the stream processing input path or to only process new files arriving after initial setup. This option is evaluated only when you start a stream for the first time. Changing this option after restarting the stream has no effect. |
| `cloudFiles.inferColumnTypes` | `false` | `true`, `false` | Whether to infer exact column types when leveraging schema inference. By default, columns are inferred as strings when inferring JSON and CSV datasets. See [schema inference](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/schema) for more details. |
| `cloudFiles.maxBytesPerTrigger` | None | A byte string such as `10g` | The maximum number of new bytes to be processed in every trigger. This is a soft maximum. If you have files that are 3 GB each, Azure Databricks processes 12 GB in a micro-batch. An individual file is never split across micro-batches; it is always processed in full within a single one, even when its size exceeds this limit. When used together with `cloudFiles.maxFilesPerTrigger`, Azure Databricks consumes up to the lower limit of `cloudFiles.maxFilesPerTrigger` or `cloudFiles.maxBytesPerTrigger`, whichever is reached first. This option has no effect when used with `Trigger.Once()` (`Trigger.Once()` is deprecated). In Databricks Runtime 18.0 and above, this option is dynamically configured and does not need to be set manually. |
| `cloudFiles.maxFileAge` | None | A duration string | How long a file event is tracked for deduplication purposes. Databricks does not recommend tuning this parameter unless you are ingesting data at the order of millions of files an hour. See the section on [File event tracking](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/production#max-file-age) for more details. Tuning `cloudFiles.maxFileAge` too aggressively can cause data quality issues such as duplicate ingestion or missing files. Therefore, Databricks recommends a conservative setting for `cloudFiles.maxFileAge`, such as 90 days, which is similar to what comparable data ingestion solutions recommend. |
| `cloudFiles.maxFilesPerTrigger` | `1000` | Positive integers | The maximum number of new files to be processed in every trigger. When used together with `cloudFiles.maxBytesPerTrigger`, Azure Databricks consumes up to the lower limit of `cloudFiles.maxFilesPerTrigger` or `cloudFiles.maxBytesPerTrigger`, whichever is reached first. This option has no effect when used with `Trigger.Once()` (deprecated). In Databricks Runtime 18.0 and above, this option is dynamically configured and does not need to be set manually. |
| `cloudFiles.partitionColumns` | None | A comma-separated list of column names | A comma-separated list of Hive-style partition columns that you would like inferred from the directory structure of the files. Hive-style partition columns are key-value pairs combined by an equality sign such as `<base-path>/a=x/b=1/c=y/file.format`. In this example, the partition columns are `a`, `b`, and `c`. By default these columns are automatically added to your schema if you are using schema inference and specify the `<base-path>` to load data from. If you specify a schema, Auto Loader expects these columns to be included in the schema. If you do not want these columns as part of your schema, you can specify `""` to ignore these columns. In addition, you can use this option when you want columns to be inferred the file path in complex directory structures, like the example below: `<base-path>/year=2022/week=1/file1.csv` `<base-path>/year=2022/month=2/day=3/file2.csv` `<base-path>/year=2022/month=2/day=4/file3.csv` Specifying `cloudFiles.partitionColumns` as `year,month,day` returns `year=2022` for `file1.csv`, but the `month` and `day` columns are `null`. `month` and `day` are parsed correctly for `file2.csv` and `file3.csv`. |
| `cloudFiles.schemaEvolutionMode` | `addNewColumns` when a schema is not specified, `none` otherwise | `addNewColumns`, `none`, `rescue`, `failOnNewColumns` | The mode for evolving the schema as new columns are discovered in the data. By default, columns are inferred as strings when inferring JSON datasets. See [schema evolution](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/schema) for more details. |
| `cloudFiles.schemaHints` | None | A schema string | Schema information that you specify to Auto Loader during schema inference. See [schema hints](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/schema) for more details. |
| `cloudFiles.schemaLocation` | None (required to infer the schema) | A path string | The location to store the inferred schema and subsequent changes. See [schema inference](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/schema) for more details. |
| `cloudFiles.useStrictGlobber` | `false` | `true`, `false` | Whether to use a strict globber that matches the default globbing behavior of other file sources in Apache Spark. See [Common data loading patterns](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/patterns) for more details. Available in Databricks Runtime 12.2 LTS and above. |
| `cloudFiles.validateOptions` | `true` | `true`, `false` | Whether to validate Auto Loader options and return an error for unknown or inconsistent options. |

#### Directory listing

The following option applies when using directory listing mode.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `cloudFiles.useIncrementalListing` (deprecated) | `auto` on Databricks Runtime 17.2 and below, `false` on Databricks Runtime 17.3 and above | `auto`, `true`, `false` | This feature has been deprecated. Databricks recommends using [file notification mode with file events](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/file-notification-mode#file-events) instead of `cloudFiles.useIncrementalListing`. Whether to use the incremental listing rather than the full listing in directory listing mode. By default, Auto Loader makes the best effort to automatically detect if a given directory is applicable for the incremental listing. You can explicitly use the incremental listing or use the full directory listing by setting it as `true` or `false` respectively. Incorrectly enabling incremental listing on a non-lexically ordered directory prevents Auto Loader from discovering new files. Works with Azure Data Lake Storage (`abfss://`), S3 (`s3://`), and GCS (`gs://`). Available in Databricks Runtime 9.1 LTS and above. |

#### File notification

For information about configuring file notification mode, including required cloud permissions, setup instructions, and authentication methods, see [Configure Auto Loader streams in file notification mode](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/file-notification-mode).

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `cloudFiles.fetchParallelism` | `1` | Positive integers | Number of threads to use when fetching messages from the queueing service. Do not use when `cloudFiles.useManagedFileEvents` is set to `true`. |
| `cloudFiles.pathRewrites` | None | A JSON map string | Required only if you specify a `queueUrl` that receives file notifications from multiple S3 buckets and you want to use mount points configured for accessing data in these containers. Use this option to rewrite the prefix of the `bucket/key` path with the mount point. Only prefixes can be rewritten. For example, for the configuration `{"<databricks-mounted-bucket>/path": "dbfs:/mnt/data-warehouse"}`, the path `s3://<databricks-mounted-bucket>/path/2017/08/fileA.json` is rewritten to `dbfs:/mnt/data-warehouse/2017/08/fileA.json`. Do not use when `cloudFiles.useManagedFileEvents` is set to `true`. |
| `cloudFiles.resourceTag` | None | Key-value tag strings | A series of key-value tag pairs to help associate and identify related resources, for example: `cloudFiles.option("cloudFiles.resourceTag.myFirstKey", "myFirstValue")`  `.option("cloudFiles.resourceTag.mySecondKey", "mySecondValue")` Do not use when `cloudFiles.useManagedFileEvents` is set to `true`. Instead set resource tags using the cloud provider console. For more information, see [Cloud provider resource tags](#f1). |
| `cloudFiles.useManagedFileEvents` | `false` | `true`, `false` | When set to `true`, Auto Loader uses the file events service to discover files in your external location. You can use this option only if the load path is in an external location with file events enabled. See  [Use file notification mode with file events](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/file-notification-mode#file-events). File events provide notifications-level performance in file discovery, because Auto Loader can discover new files after the last run. Unlike directory listing, this process does not need to list all files in the directory. There are some situations when Auto Loader uses directory listing even though the file events option is enabled:   - During initial load, when `includeExistingFiles` is set to `true`, a full directory listing takes place to discover all of the files that were present in the directory before Auto Loader started. - The file events service optimizes file discovery by caching the most recently created files. If Auto Loader runs infrequently, this cache can expire, and Auto Loader falls back to directory listing to discover files and update the cache. To avoid this scenario, invoke Auto Loader at least once every seven days.   See [When does Auto Loader with file events use directory listing?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/file-events-explained#dir-listing-in-file-events) for a comprehensive list of situations when Auto Loader uses directory listing with this option. Available in Databricks Runtime 14.3 LTS and above. |
| `cloudFiles.listOnStart` | `false` | `true`, `false` | When set to `true`, Auto Loader performs a full directory listing when the stream starts, instead of starting with the continuation token in the checkpoint. Use this option to recover from errors, such as `CF_MANAGED_FILE_EVENTS_INVALID_CONTINUATION_TOKEN`. See [How do I recover from a `CF_MANAGED_FILE_EVENTS_INVALID_CONTINUATION_TOKEN` error?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/faq#continuation-error). |
| `cloudFiles.useNotifications` | `false` | `true`, `false` | Whether to use file notification mode to determine when there are new files. If `false`, use directory listing mode. See [Compare Auto Loader file detection modes](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/file-detection-modes). Do not use when `cloudFiles.useManagedFileEvents` is set to `true`. |

##### Cloud provider resource tags

Auto Loader adds the following key-value tag pairs by default on a best-effort basis:

- `vendor`: `Databricks`
- `path`: The location from where the data is loaded. Unavailable in GCP due to labeling limitations.
- `checkpointLocation`: The location of the stream's checkpoint. Unavailable in GCP due to labeling limitations.
- `streamId`: A globally unique identifier for the stream.

Databricks reserves these key names, and you cannot overwrite their values.

For more information on Azure, see [Naming Queues and Metadata](https://learn.microsoft.com/en-us/rest/api/storageservices/naming-queues-and-metadata) and the coverage of `properties.labels` in [Event Subscriptions](https://learn.microsoft.com/en-us/rest/api/eventgrid/controlplane/event-subscriptions/create-or-update). Auto Loader stores these key-value tag pairs in JSON as labels.

#### Cloud-specific

Auto Loader has options for configuring cloud infrastructure for file notification mode. For required cloud permissions and setup instructions, see [Configure Auto Loader streams in file notification mode](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/file-notification-mode).

##### Azure

You must specify values for all of the following options if you specify `cloudFiles.useNotifications` = `true` and you want Auto Loader to set up the notification services for you:

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `cloudFiles.resourceGroup` | None | Any string | The Azure Resource Group in which the storage account is created. |
| `cloudFiles.subscriptionId` | None | Any string | The Azure Subscription ID in which the resource group is created. |
| `databricks.serviceCredential` | None | Any string | The name of your Databricks [service credential](<../../06_Data_guides/service_credentials.md>). Available in Databricks Runtime 16.1 and above. |

If a Databricks service credential is not available, you can specify the following authentication options instead:

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `cloudFiles.clientId` | None | Any string | The client ID or application ID of the service principal. |
| `cloudFiles.clientSecret` | None | Any string | The client secret of the service principal. |
| `cloudFiles.connectionString` | None | A connection string | The connection string for the storage account, based on either account access key or shared access signature (SAS). |
| `cloudFiles.tenantId` | None | Any string | The Azure Tenant ID in which the service principal is created. |

Specify the following option only if you set `cloudFiles.useNotifications` = `true` and you want Auto Loader to use an existing queue:

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `cloudFiles.queueName` | None | Any string | The name of the Azure queue. If specified, the cloud files source directly consumes events from this queue instead of setting up its own Azure Event Grid and Queue Storage services. In that case, your `databricks.serviceCredential` or `cloudFiles.connectionString` requires only read permissions on the queue. |
