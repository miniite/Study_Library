---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/output_mode/04_Stateful_streaming_and_output_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Select an output mode for Structured Streaming - Stateful streaming and output modes example

[← Configuration examples](<03_Configuration_examples.md>) · [overview ↑](<_index.md>) · section 4/4 of [Select an output mode for Structured Streaming](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Structured Streaming has three output modes for stateful queries: append, update, and complete. Choose one based on your sink and downstream latency needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/output-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example is meant to help you reason through how output mode interacts with watermarks for stateful streaming.

Consider a streaming aggregation that calculates the total revenue generated each hour at a store with a watermark delay of 15 minutes. The first microbatch processes the following records:

- $15 at 2:40pm
- $10 at 2:30pm
- $30 at 3:10pm

At this point, the engine's watermark is 2:55pm because it subtracts 15 minutes (the delay) from the maximum time seen (3:10pm). The streaming aggregation operator has the following in its state:

- `[2pm, 3pm]`: $25
- `[3pm, 4pm]`: $30

The following table outlines what would happen in each output mode:

| Output mode | Result and reason |
| --- | --- |
| Append | The streaming aggregation operator does not emit anything downstream. This is because both of these windows might change as new values appear with a subsequent trigger: the watermark of 2:55pm indicates that records after 2:55pm might still arrive, and those records might fall into either the `[2pm, 3pm]` window or the `[3pm, 4pm]` window. |
| Update | The operator emits both records, because both records received updates. |
| Complete | The operator emits all records. |

Now, suppose that the stream receives one more record:

- $20 at 3:20pm

The watermark updates to 3:05pm because the engine subtracts 15 minutes from 3:20pm. At this point, the streaming aggregation operator has the following in its state:

- `[2pm, 3pm]`: $25
- `[3pm, 4pm]`: $50

The following table outlines what would happen in each output mode:

| Output mode | Result and reason |
| --- | --- |
| Append | The streaming aggregation operator observes the watermark of 3:05pm is greater than the end of the `[2pm, 3pm]` window. By the definition of the watermark, that window can no longer change, so it emits the `[2pm, 3pm]` window. |
| Update | The streaming aggregation operator emits the `[3pm, 4pm]` window because the state value has changed from $30 to $50. |
| Complete | The operator emits all records. |

The following summarizes how stateful operators behave in each append mode:

- In append mode, write records once after the watermark delay.
- In update mode, write records that have changed since the previous trigger.
- In complete mode, write all records ever produced by the stateful operator.
