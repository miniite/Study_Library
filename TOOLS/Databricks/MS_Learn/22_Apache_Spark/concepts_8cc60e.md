---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/concepts_8cc60e"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Real-time mode concepts

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/concepts)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn what real-time mode (RTM) is in Structured Streaming, how it achieves low latency, and when to use it for operational streaming workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/concepts](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## What is real-time mode?

Real-time mode (RTM) is a trigger type for Structured Streaming that is up to 100x faster than micro-batch mode. Use RTM for operational workloads that require immediate response to streaming data, such as fraud detection and real-time personalization.

Real-time mode is also available in Lakeflow pipelines on classic compute and serverless compute. See [Use real-time mode in Lakeflow pipelines](<../07_Data_Engineering/real_time/_index.md>).

## How real-time mode achieves low latency

Real-time mode improves the execution architecture by:

- Executing long-running batches (the default is five minutes), in which the system processes data as it becomes available in the source.
- Scheduling all stages of the query simultaneously. This requires the number of available task slots to be equal to or greater than the number of tasks of all the stages in a batch.
- Passing data between stages as soon as it is produced using a streaming shuffle.

Between batches, Structured Streaming checkpoints progress and publishes metrics. The batch duration affects checkpointing frequency:

- For longer batches, checkpointing occurs less frequently, which means longer replays on failure and delayed metrics availability.
- For shorter batches, checkpointing occurs more frequently, which may affect latency.

Azure Databricks recommends benchmarking real-time mode against your target workload to find the appropriate trigger interval.

## When to use real-time mode

Select real-time mode when your use case requires:

- **Sub-second latency**: Applications that need to respond to data within milliseconds. For example, blocking or flagging a credit card transaction in real time if a fraud score exceeds a threshold based on unusual location, large transaction size, or rapid spending patterns.
- **Operational decision-making**: Systems that trigger immediate actions based on incoming data. For example, delivering a promotional message when clickstream data shows a user has been browsing for a product, offering a discount if they purchase within the next 15 minutes.
- **Continuous processing**: Workloads where data must be processed as soon as it arrives, rather than in periodic batches.

Use micro-batch mode (the default Structured Streaming trigger) when your use case requires:

- **Analytical processing**: ETL pipelines, data transformations, and medallion architecture implementations where latency requirements are measured in seconds or minutes.
- **Cost optimization**: Workloads where sub-second latency is not required, as real-time mode requires dedicated compute resources.
- **Faster recovery**: Workloads that need frequent checkpoints to minimize replay time after a failure.

## Feature support and limitations

For a complete list of supported environments, languages, compute types, sources, sinks, operators, and known limitations, see [Real-time mode reference](<reference.md>).

## Additional resources

- [Set up real-time mode](<setup.md>)
- [Tutorial: Run a real-time streaming workload](<tutorial_f2e6f7.md>)
- [Real-time mode examples](<examples/_index.md>)
- [Optimize and monitor real-time mode query performance](<performance.md>)
- [Real-time mode reference](<reference.md>)
- [Structured Streaming concepts](<concepts.md>)
- [Use real-time mode in Lakeflow pipelines](<../07_Data_Engineering/real_time/_index.md>)
