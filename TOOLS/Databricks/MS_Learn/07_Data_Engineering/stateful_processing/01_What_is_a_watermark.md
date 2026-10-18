---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/stateful_processing/01_What_is_a_watermark"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize stateful processing with watermarks - What is a watermark?

[← overview](<_index.md>) · [How do you define a watermark? →](<02_How_do_you_define_a_watermark.md>) · section 1/6 of [Optimize stateful processing with watermarks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Use watermarks for stateful stream processing in Lakeflow pipelines (aggregations, joins, and deduplication) to bound state and enable incremental processing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing](https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In stream processing, a *watermark* is an Apache Spark feature that can define a time-based threshold for processing data when performing stateful operations such as aggregations. Data arriving is processed until the threshold is reached, at which point the time window defined by the threshold is closed. Watermarks can be used to avoid problems during query processing, mainly when processing larger datasets or long-running processing. These problems can include high latency in producing results and even out-of-memory (OOM) errors because of the amount of data kept in state during processing. Because streaming data is inherently unordered, watermarks also support correctly calculating operations like time-window aggregations.

To learn more about using watermarks in stream processing, see [Watermarking in Apache Spark Structured Streaming](https://www.databricks.com/blog/2022/08/22/feature-deep-dive-watermarking-apache-spark-structured-streaming.html) and [Apply watermarks to control data processing thresholds](<../../22_Apache_Spark/watermarks/_index.md>).
