---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/output_mode/01_What_is_output_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Select an output mode for Structured Streaming - What is output mode?

[← overview](<_index.md>) · [Production considerations →](<02_Production_considerations.md>) · section 1/4 of [Select an output mode for Structured Streaming](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Structured Streaming has three output modes for stateful queries: append, update, and complete. Choose one based on your sink and downstream latency needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Structured Streaming query's output mode determines which records the query's operators emit during each trigger. The three types of records that can be emitted are:

- Records that future processing does not change.
- The records that have changed since the last trigger.
- All records in the state table.

Knowing which types of records to emit is important for stateful operators because a particular row produced by a stateful operator might change from trigger to trigger. For example, as a streaming aggregation operator receives more rows for a particular window, that window's aggregation values might change across triggers.

For stateless operators, the distinction between record types does not affect the behavior of the operator. The records a stateless operator emits during a trigger are always the source records processed during that trigger.

## Available output modes

There are three output modes that tell an operator which records to emit during a particular trigger:

| Output Mode | Description |
| --- | --- |
| **Append mode (default)** | By default, streaming queries run in append mode. In this mode, operators only emit rows that don't change in future triggers. Stateful operators use the watermark to determine when this happens. |
| **Update mode** | In update mode, operators emit all rows that changed during the trigger, even if the emitted record might change in a subsequent trigger. |
| **Complete mode** | Complete mode only works with streaming aggregations. In complete mode, all resulting rows ever produced by the operator are emitted downstream. |
