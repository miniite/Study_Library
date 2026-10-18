---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/production_5d6866/01_Reduce_latency_for_operational_str"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/production"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Production considerations for Structured Streaming - Reduce latency for operational streaming

[← overview](<_index.md>) · [Design streaming workloads to expect failure →](<02_Design_streaming_workloads_to_expe.md>) · section 1/4 of [Production considerations for Structured Streaming](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Run production Structured Streaming workloads as Lakeflow Jobs or pipelines on Azure Databricks. Configure compute, reduce latency, and recover from failures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/production](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/production); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Operational streaming workloads ingest, transform, and act on data in near real time. Common examples include fraud detection, anomaly detection, personalization, and real-time monitoring and alerting, where delayed processing directly affects business outcomes. Low latency for these workloads typically means tens to hundreds of milliseconds, though many teams set service level agreements (SLAs) in the seconds range to account for variability at higher percentiles.

Choose a processing mode based on your workload's latency requirements:

- Use real-time mode (RTM) for sub-second operational workloads. RTM is up to 100x faster than micro-batch mode, with end-to-end latency as low as five milliseconds.
- Use micro-batch mode for analytical pipelines and ETL workloads with latency requirements measured in seconds or minutes.

See [Real-time mode concepts](<../../22_Apache_Spark/concepts_8cc60e.md>).

When real-time mode doesn't fit your workload, the following best practices reduce latency for micro-batch Structured Streaming:

- **Output mode**: Use update mode where your query operators and sink support it. Update mode emits updated rows after each trigger and keeps updating them until the watermark expires, so make your downstream sink idempotent to handle updated results. Use append mode for workloads that update mode doesn't support, such as stream-stream joins, or when you can drop late-arriving data. Don't use complete mode for low latency. See [Select an output mode for Structured Streaming](<../../22_Apache_Spark/output_mode/_index.md>).
- **Trigger**: Use a `processingTime` trigger with a `0` interval, which starts the next micro-batch as soon as the previous one finishes and new data is available. This delivers the lowest micro-batch latency, but it increases cloud storage API costs. Don't use `AvailableNow`, `Once`, or `Continuous` for operational workloads. See [Configure Structured Streaming trigger intervals](<../../22_Apache_Spark/triggers.md>).
- **Watermark**: Set the watermark long enough to include the late-arriving data that your workload must not drop. The watermark controls how long the query accepts out-of-order event-time data before dropping it and evicting state, so a watermark that is too short silently discards valid late records. Within that constraint, a shorter watermark lowers latency and retains less state, and a longer watermark tolerates more late data at the cost of latency and state. A small multiple of your latency SLA, such as 2x, is a reasonable starting point for tuning. See [Apply watermarks to control data processing thresholds](<../../22_Apache_Spark/watermarks/_index.md>).
- **Sources and sinks**: Read from low-latency sources such as message buses (Apache Kafka, Amazon Kinesis, Apache Pulsar, or Google Cloud Pub/Sub) or change data feeds from Delta Lake and Apache Iceberg tables. Write to low-latency, high-throughput sinks such as message buses, operational databases, or `foreach` sinks. Design sink operations to be idempotent so that downstream consumers handle duplicates and late-arriving data.
- **State and checkpointing**: For stateful queries, use the RocksDB state store, which is required for both changelog checkpointing and asynchronous state checkpointing. Enable changelog checkpointing to persist only incremental state changes. When state checkpointing is the bottleneck in your batch duration, enable asynchronous state checkpointing to overlap checkpoint writes with the next micro-batch, after reviewing its failure-recovery and cluster-resizing caveats. Give each query its own checkpoint directory in durable cloud storage. See [Configure RocksDB state store on Azure Databricks](<../rocksdb_state_store.md>), [Asynchronous state checkpointing for stateful queries](<../async_checkpointing.md>), and [Structured Streaming checkpoints](<../../22_Apache_Spark/checkpoints/_index.md>).
- **Offset management**: To reduce latency from offset checkpointing in continuous streams, enable asynchronous progress tracking, which updates the offset and commit logs without blocking data processing. It isn't compatible with the `AvailableNow` or `Once` triggers. See [Asynchronous progress tracking](<../async_progress_checking.md>).
- **Storage hops**: Keep computation within a single streaming pipeline where possible. Splitting logic across multiple jobs or pipelines adds storage hops that increase latency.
