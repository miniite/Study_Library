---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/production_5d6866/03_When_a_job_retries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/production"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Production considerations for Structured Streaming - When a job retries

[← Design streaming workloads to expect failure](<02_Design_streaming_workloads_to_expe.md>) · [When to use `awaitTermination()` →](<04_When_to_use_awaitTermination.md>) · section 3/4 of [Production considerations for Structured Streaming](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Run production Structured Streaming workloads as Lakeflow Jobs or pipelines on Azure Databricks. Configure compute, reduce latency, and recover from failures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/production](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/production); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can schedule multiple tasks as part of a Azure Databricks job. When you configure a job using the continuous trigger, you cannot set dependencies between tasks.

You might choose to schedule multiple streams in a single job using one of the following approaches:

- **Multiple tasks**: Define a job with multiple tasks that run streaming workloads using the continuous trigger.
- **Multiple queries**: Define multiple streaming queries in the source code for a single task.

You can also combine these strategies. The following table compares these approaches.

| Strategy | Multiple tasks | Multiple queries |
| --- | --- | --- |
| How is compute shared? | Databricks recommends deploying jobs compute appropriately sized to each streaming task. You can optionally share compute across tasks. | All queries share the same compute. You can optionally assign queries to [scheduler pools](<../multiple_streams.md#scheduler-pool>). |
| How are retries handled? | All tasks must fail before the job retries. | The task retries if any query fails. |

For more details on working with multiple tasks or queries, see [Run multiple Structured Streaming queries on the same cluster](<../multiple_streams.md>).

## Configure Structured Streaming jobs to restart streaming queries on failure

Databricks recommends that you configure all streaming workloads using the continuous trigger. See [Run jobs continuously](<../continuous.md>).

The continuous trigger has the following behavior by default:

- Prevents more than one concurrent run of the job.
- Starts a new run when a previous run fails.
- Uses exponential backoff for retries.

Databricks recommends always using jobs compute instead of all-purpose compute when scheduling workflows. On job failure and retry, new compute resources deploy.

Note

Databricks recommends that you do not use `streamingQuery.awaitTermination()` or `spark.streams.awaitAnyTermination()`. See [When to use `awaitTermination()`](#await-termination).
