---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/real_time/04_Operator_support"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/real-time"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use real-time mode in Lakeflow pipelines - Operator support

[← Code examples](<03_Code_examples.md>) · [overview ↑](<_index.md>) · section 4/4 of [Use real-time mode in Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Configure real-time mode in Lakeflow pipelines to achieve sub-second latency for operational streaming workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/real-time](https://learn.microsoft.com/en-us/azure/databricks/ldp/real-time); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Category | Operator | Supported |
| --- | --- | --- |
| Stateless | Selection, Projection | ✓ |
| UDFs | Scala UDF | ✓ (with limitations) |
| UDFs | Python UDF | ✓ (with limitations) |
| Aggregation | sum, count, max, min, avg | ✓ |
| Windowing | Tumbling, Sliding | ✓ |
| Windowing | Session | Not supported |
| Deduplication | `dropDuplicates` | ✓ (unbounded state) |
| Deduplication | `dropDuplicatesWithinWatermark` | Not supported |
| Joins | Broadcast table join | ✓ |
| Joins | Stream-to-stream join | Not supported |
| Custom | `transformWithState` | ✓ (with behavioral differences) |
| Custom | `union` | ✓ (with limitations) |
| Custom | `forEach` | Not supported |
| Custom | `flatMapGroupsWithState` | Not supported |
| Custom | `mapPartitions` | Not supported |
| Custom | `forEachBatch` | Not supported |

### `transformWithState` in real-time mode

`transformWithState` is supported in real-time mode with the following differences from micro-batch processing:

- `handleInputRows` is invoked once per row rather than once per key per batch. The `inputRows` iterator yields a single value per invocation.
- Event-time timers are not supported. Processing-time timers fire when a long-running batch terminates if no data has arrived.
- `transformWithStateInPandas` is not supported.

### Pandas UDFs in real-time mode

To minimize latency with pandas UDFs, set `spark.sql.execution.arrow.maxRecordsPerBatch` to `1`. This optimizes for latency at the expense of throughput. If throughput is also important, set this value to `100` or higher.

## Monitor real-time mode performance

Real-time mode exposes latency metrics in `StreamingQueryProgress` under the `latencies` field. Access these metrics via a `StreamingQueryListener` or by inspecting the `lastProgress` property on the streaming query.

| Metric | Description |
| --- | --- |
| `processingLatencyMs` | Time between when a record is read by the flow and when it is fully processed by the flow |
| `sourceQueuingLatencyMs` | Time between when a record is successfully written to the message bus (for example, log append time in Kafka) and when it is first read by the flow |
| `e2eLatencyMs` | Total end-to-end latency from when the record is produced at the source to when it is fully processed by the flow |

Each metric is reported as p50, p90, p95, and p99 percentiles.

## Limitations

One real-time flow per pipeline is recommended. Multiple flows are allowed, but task slot contention across flows increases latency.

For a complete list of operator and source limitations, see [Real-time mode limitations](<../../22_Apache_Spark/limitations.md>).

## Additional resources

- [Real-time mode concepts](<../../22_Apache_Spark/concepts_8cc60e.md>)
- [Real-time mode reference](<../../22_Apache_Spark/reference.md>)
- [Triggered vs. continuous pipeline mode](<../pipeline_mode.md>)
- [Configure classic compute for pipelines](<../configure_compute.md>)
