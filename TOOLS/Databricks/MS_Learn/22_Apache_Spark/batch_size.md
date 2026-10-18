---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/batch_size"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/batch-size"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Structured Streaming batch size on Azure Databricks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/batch-size)

<!-- explainer:start -->
> **From Microsoft Learn** - Limiting the input rate for Structured Streaming queries helps to maintain a consistent batch size and prevents large batches from leading to spill and cascading micro-batch processing delays.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/batch-size](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/batch-size); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to use admission controls to maintain a consistent batch size for streaming queries.

Admission controls limit the input rate for Structured Streaming queries, which can help maintain a consistent batch size and prevent large batches from causing spill and cascading micro-batch processing delays.

Azure Databricks provides the same options to control Structured Streaming batch sizes for both Delta Lake and Auto Loader.

Note

You can modify admission control settings without resetting the checkpoint for a streaming query. See [Recover after changes in a Structured Streaming query](<checkpoints/_index.md>).

Changing admission control settings to increase or decrease batch size has performance implications. To optimize your workload, you might need to adjust your compute configurations.

Warning

If a microbatch is planned when a stream stops, any change to admission controls does not take effect until after the planned microbatch is completed. For example, when a stream stops after a failed transaction, you may need to delete the checkpoint to force the stream to reprocess the transaction with the new admission controls. This behavior occurs because Structured Streaming is idempotent and microbatches must contain the same data on repeat executions. See [Structured Streaming semantics](https://spark.apache.org/docs/latest/streaming-programming-guide.html#basic-semantics).

## Limit input rate with maxFilesPerTrigger

Setting `maxFilesPerTrigger` (or `cloudFiles.maxFilesPerTrigger` for Auto Loader) specifies an upper-bound for the number of files processed in each micro-batch.

## Limit input rate with maxBytesPerTrigger

Setting `maxBytesPerTrigger` (or `cloudFiles.maxBytesPerTrigger` for Auto Loader) sets a “soft max” for the amount of data processed in each micro-batch. This means that a batch processes approximately this amount of data and may process more than the limit in order to make the streaming query move forward in cases when the smallest input unit is larger than this limit. There is no default for this setting.

For example, if you specify a byte string such as `10g` to limit each microbatch to 10 GB of data and you have files that are 3 GB each, Azure Databricks processes 12 GB in a microbatch.

## Setting multiple input rates together

If you use `maxBytesPerTrigger` in conjunction with `maxFilesPerTrigger`, the micro-batch processes data until reaching the lower limit of either `maxFilesPerTrigger` or `maxBytesPerTrigger`.

## Limiting input rates for other Structured Streaming sources

Streaming sources such as Apache Kafka each have custom input limits, such as `maxOffsetsPerTrigger`. For more details, see [Ingest with SQL and Spark APIs](https://learn.microsoft.com/en-us/azure/databricks/ingestion/).
