---
id: "TOOLS/Databricks/MS_Learn/21_Tables/disk_cache"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/disk-cache"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize performance with caching on Azure Databricks

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/disk-cache)

<!-- explainer:start -->
> **From Microsoft Learn** - Azure Databricks disk caching copies remote Parquet and Delta Lake data files to local node storage so repeated reads run faster. Compare it to the Spark cache.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/disk-cache](https://learn.microsoft.com/en-us/azure/databricks/optimizations/disk-cache); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Reading data from cloud object storage is slower than reading from local disk. Without caching, queries and notebooks that read the same Parquet data files repeatedly fetch them from cloud object storage every time.

Azure Databricks uses disk caching to speed up data reads. When a node fetches a Parquet data file from remote storage, it automatically stores a copy on its local storage in a fast intermediate format. Later reads of the same data run locally and are significantly faster. The cache works for all Parquet data files, including Delta Lake tables.

Note

In SQL warehouses and Databricks Runtime 14.2 and above, the `CACHE SELECT` command is ignored. An enhanced disk caching algorithm is used instead.

## Best practices

The disk cache helps most with workloads that read the same data many times, such as repeated or iterative queries on the same tables. Azure Databricks enables it automatically on worker instance types that support it. To help the disk cache speed up reads, follow these practices:

- Choose a worker instance type that supports disk caching. See [Selecting instance types to use disk caching](#worker-instance-type).
- Use the disk cache instead of the Apache Spark cache for repeated reads of Parquet and Delta Lake data. See [Compare the disk cache and the Spark cache](#spark-cache).

## Delta cache renamed to disk cache

Disk caching on Azure Databricks was formerly referred to as the Delta cache and the DBIO cache. Disk caching behavior is a proprietary Azure Databricks feature. This name change seeks to resolve confusion that it was part of the Delta Lake protocol.

## Compare the disk cache and the Spark cache

The Azure Databricks disk cache differs from Apache Spark caching. Databricks recommends using automatic disk caching.

The following table summarizes the key differences between disk and Apache Spark caching so that you can choose the best tool for your workflow:

| Feature | disk cache | Apache Spark cache |
| --- | --- | --- |
| Stored as | Local files on a worker node. | In-memory blocks, but it depends on storage level. |
| Applied to | Any Parquet table stored on ABFS and other file systems. | Any DataFrame or RDD. |
| Triggered | Automatically, on the first read (if cache is enabled). | Manually, requires code changes. |
| Evaluated | Lazily. | Lazily. |
| Availability | Enabled by default on certain node types. You enable or disable it with configuration flags. | Always available. |
| Evicted | Automatically in LRU fashion or on any file change, manually when restarting a cluster. | Automatically in LRU fashion, manually with `unpersist`. |

## Disk cache consistency

The disk cache automatically detects when data files are created, deleted, modified, or overwritten and updates its content accordingly. You can write, modify, and delete table data with no need to explicitly invalidate cached data. Any stale entries are automatically invalidated and evicted from the cache.

## Selecting instance types to use disk caching

The recommended (and easiest) way to use disk caching is to choose a worker type with SSD volumes when you configure your cluster. Such workers are enabled and configured for disk caching.

The disk cache is configured to use at most half of the space available on the local SSDs provided with the worker nodes. For configuration options, see [Configure the disk cache](#configure-cache).

## Configure the disk cache

Databricks recommends that you choose cache-accelerated worker instance types for your compute. Such instances are automatically configured optimally for the disk cache.

Note

When a worker is decommissioned, the Spark cache stored on that worker is lost. So if autoscaling is enabled, there is some instability with the cache. Spark would then need to reread missing partitions from source as needed.

### Configure disk usage

To configure how the disk cache uses the worker nodes' local storage, specify these [Spark configuration](<../18_Compute/configure/10_Advanced_settings.md#spark-configuration>) settings during cluster creation:

- `spark.databricks.io.cache.maxDiskUsage`: disk space per node reserved for cached data in bytes
- `spark.databricks.io.cache.maxMetaDataCache`: disk space per node reserved for cached metadata in bytes
- `spark.databricks.io.cache.compression.enabled`: should the cached data be stored in compressed format

Example configuration:

```ini
spark.databricks.io.cache.maxDiskUsage 50g
spark.databricks.io.cache.maxMetaDataCache 1g
spark.databricks.io.cache.compression.enabled false
```

### Enable or disable the disk cache

To see the current setting for the disk cache, run:

```scala
spark.conf.get("spark.databricks.io.cache.enabled")
```

To enable and disable the disk cache, run:

```scala
spark.conf.set("spark.databricks.io.cache.enabled", "[true | false]")
```

Disabling the cache does not result in dropping the data that is already in the local storage. Instead, it prevents queries from adding new data to the cache and reading data from the cache.
