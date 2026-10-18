---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/watermarks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply watermarks to control data processing thresholds

**Learn page, split into 6 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn the basic concepts of watermarking and recommendations for using watermarks to control state information in common stateful streaming operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/watermarks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes watermarking concepts and has recommendations for using watermarks in common stateful streaming operations.

Streaming queries accumulate state data over time. Watermarks automatically remove old state data to prevent memory errors and increased processing latency.

## Sections (read in order)

1. [What is a watermark?](<01_What_is_a_watermark.md>)
2. [How do watermarks affect processing time and throughput?](<02_How_do_watermarks_affect_processin.md>)
3. [Control late data threshold with a multiple watermarks policy](<03_Control_late_data_threshold_with_a.md>)
4. [Apply watermarks to distinct operations](<04_Apply_watermarks_to_distinct_opera.md>)
5. [Drop duplicates within watermark](<05_Drop_duplicates_within_watermark.md>)
6. [Use case examples](<06_Use_case_examples.md>)
