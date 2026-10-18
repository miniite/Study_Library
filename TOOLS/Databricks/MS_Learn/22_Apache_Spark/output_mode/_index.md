---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/output_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Select an output mode for Structured Streaming

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode)

<!-- explainer:start -->
> **From Microsoft Learn** - Structured Streaming has three output modes for stateful queries: append, update, and complete. Choose one based on your sink and downstream latency needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Selecting the right output mode determines how a stateful Structured Streaming query emits results and affects your pipeline's latency and cost. Only stateful streams containing aggregations require an output mode configuration.

Joins only support the append output mode, and output mode doesn't impact deduplication. The arbitrary stateful operators `mapGroupsWithState` and `flatMapGroupsWithState` emit records using their own custom logic, so the stream's output mode doesn't affect their behavior.

For stateless streaming, all output modes behave the same.

To configure output mode correctly, you must understand stateful streaming, watermarks, and triggers. See the following articles:

- [What is stateful streaming?](<../stateful_streaming.md>)
- [Apply watermarks to control data processing thresholds](<../watermarks/_index.md>)
- [Configure Structured Streaming trigger intervals](<../triggers.md>)

## Sections (read in order)

1. [What is output mode?](<01_What_is_output_mode.md>)
2. [Production considerations](<02_Production_considerations.md>)
3. [Configuration examples](<03_Configuration_examples.md>)
4. [Stateful streaming and output modes example](<04_Stateful_streaming_and_output_mode.md>)
