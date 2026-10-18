---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/real_time"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/real-time"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use real-time mode in Lakeflow pipelines

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/real-time)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure real-time mode in Lakeflow pipelines to achieve sub-second latency for operational streaming workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/real-time](https://learn.microsoft.com/en-us/azure/databricks/ldp/real-time); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Real-time mode enables ultra-low-latency data processing, with end-to-end latency as low as five milliseconds. Use real-time mode for operational workloads that require immediate response to streaming data, such as fraud detection and real-time personalization.

Real-time mode is also available directly in Structured Streaming outside of pipelines. See [Real-time mode in Structured Streaming](<../../22_Apache_Spark/real_time.md>).

## Sections (read in order)

1. [How real-time mode achieves low latency](<01_How_real_time_mode_achieves_low_la.md>)
2. [Configure real-time mode](<02_Configure_real_time_mode.md>)
3. [Code examples](<03_Code_examples.md>)
4. [Operator support](<04_Operator_support.md>)
