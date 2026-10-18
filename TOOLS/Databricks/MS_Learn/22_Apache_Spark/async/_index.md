---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/async"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Asynchronous processing with transformWithState (Beta)

**Learn page, split into 4 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async)

<!-- explainer:start -->
> **From Microsoft Learn** - Use asynchronous processing with the Python transformWithState API to run state operations concurrently for higher throughput on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Asynchronous processing for the Python row-based `transformWithState` API is in Beta. See [Azure Databricks preview releases](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Asynchronous processing is available in Databricks Runtime 19 and above, or on serverless compute with [environment version 6](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/six) or above.

Python `transformWithState` supports asynchronous processing built on [`asyncio`](https://docs.python.org/3/library/asyncio.html). By running state operations and user logic concurrently across grouping keys and batching inter-process communication, asynchronous processing has higher throughput than synchronous processing with only minor code changes. This throughput gain does not require any third-party async libraries. Advanced users can further optimize their applications with async programming patterns and async-enabled libraries.

To use asynchronous processing, implement an `AsyncStatefulProcessor` instead of the synchronous `StatefulProcessor`. The `AsyncStatefulProcessor` API mirrors the synchronous `StatefulProcessor` API, so most applications require only small changes to use the asynchronous API. See [Implement an `AsyncStatefulProcessor`](#async-support).

For the synchronous `transformWithState` API and core concepts, see [Build a custom stateful application with `transformWithState`](<../stateful_applications/_index.md>).

Note

Asynchronous processing is available for the Python row-based `transformWithState` API only. It is not supported for `transformWithStateInPandas` or for the Scala `transformWithState` API.

## Sections (read in order)

1. [Implement an `AsyncStatefulProcessor`](<01_Implement_an_AsyncStatefulProcesso.md>)
2. [Run a query with an async processor](<02_Run_a_query_with_an_async_processo.md>)
3. [Async state and timer operations](<03_Async_state_and_timer_operations.md>)
4. [Optimize with async programming patterns](<04_Optimize_with_async_programming_pa.md>)
