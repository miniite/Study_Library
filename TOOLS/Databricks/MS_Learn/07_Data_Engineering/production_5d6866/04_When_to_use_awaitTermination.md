---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/production_5d6866/04_When_to_use_awaitTermination"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/production"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Production considerations for Structured Streaming - When to use `awaitTermination()`

[← When a job retries](<03_When_a_job_retries.md>) · [overview ↑](<_index.md>) · section 4/4 of [Production considerations for Structured Streaming](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Run production Structured Streaming workloads as Lakeflow Jobs or pipelines on Azure Databricks. Configure compute, reduce latency, and recover from failures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/production](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/production); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`streamingQuery.awaitTermination()` and `spark.streams.awaitAnyTermination()` block the current thread until a streaming query terminates. Whether to use these functions depends on your execution environment.

For Lakeflow Jobs, do not use `streamingQuery.awaitTermination()` or `spark.streams.awaitAnyTermination()`. These functions are not necessary because the Jobs service automatically prevents a run from completing when a streaming query is active. Both functions block notebook cells from completing and prevent the Jobs service from tracking the streaming query, which disrupts backlog metrics and job notifications.

Use `awaitTermination()` in the following cases:

| Use case | Behavior |
| --- | --- |
| Interactive notebooks on all-purpose compute | `awaitTermination()` keeps the cell running, allows you to observe query state, and ensures that failures surface in the notebook output. |
| Local and development environments | When running a Spark program locally, the process exits when the main thread completes. Call `awaitTermination()` to keep the program alive until the streaming query finishes or fails. |
| Failure propagation to the driver | Without `awaitTermination()`, a streaming query failure in a non-job context may not propagate to the calling thread. The query can fail silently, making failures harder to detect and diagnose. Calling `awaitTermination()` raises the query exception on the driver again. |
