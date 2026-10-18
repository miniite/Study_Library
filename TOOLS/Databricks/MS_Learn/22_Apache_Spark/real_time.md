---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/real_time"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Real-time mode in Structured Streaming

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/)

<!-- explainer:start -->
> **From Microsoft Learn** - Real-time mode (RTM) is a Structured Streaming trigger for ultra-low-latency operational workloads, with end-to-end latency as low as five milliseconds.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Real-time mode is a Structured Streaming trigger type with end-to-end latency as low as five milliseconds. Use it for operational workloads that must respond to streaming data immediately, such as fraud detection and real-time personalization.

Real-time mode uses the same Structured Streaming APIs as micro-batch processing. You enable it by setting the real-time trigger on a streaming query. To compare it with the other Structured Streaming trigger types, see [Configure Structured Streaming trigger intervals](<triggers.md>).

Real-time mode is also available in Lakeflow pipelines. See [Use real-time mode in Lakeflow pipelines](<../07_Data_Engineering/real_time/_index.md>).

## Get started

| Page | Description |
| --- | --- |
| [Set up real-time mode](<setup.md>) | Configure classic compute, enable the real-time trigger, and size your cluster. |
| [Real-time mode concepts](<concepts_8cc60e.md>) | Learn how real-time mode works and when to use it instead of micro-batch mode. |
| [Tutorial: Run a real-time streaming workload](<tutorial_f2e6f7.md>) | Run your first streaming query with the real-time trigger and a rate source. |

## Build real-time applications

| Page | Description |
| --- | --- |
| [Optimize and monitor real-time mode query performance](<performance.md>) | Tune compute, reduce end-to-end latency, and monitor query performance with built-in metrics. |
| [Real-time mode limitations](<limitations.md>) | Understand known limitations for sources, unions, and `mapPartitions`. |
| [Real-time mode reference](<reference.md>) | Review supported environments, languages, compute types, sources, sinks, and operators. |
| [Real-time mode examples](<examples/_index.md>) | Explore code examples for Kafka, Kinesis, Lakebase, stateful queries, and custom sinks. |

## Additional resources

- [Structured Streaming concepts](<concepts.md>)
- [Configure Structured Streaming trigger intervals](<triggers.md>)
- [Use real-time mode in Lakeflow pipelines](<../07_Data_Engineering/real_time/_index.md>)
