---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/stateful_processing/02_How_do_you_define_a_watermark"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize stateful processing with watermarks - How do you define a watermark?

[← What is a watermark?](<01_What_is_a_watermark.md>) · [Use watermarks with stream-stream joins →](<03_Use_watermarks_with_stream_stream.md>) · section 2/6 of [Optimize stateful processing with watermarks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Use watermarks for stateful stream processing in Lakeflow pipelines (aggregations, joins, and deduplication) to bound state and enable incremental processing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing](https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You define a watermark by specifying a timestamp field and a value representing the time threshold for *late data* to arrive. Data is considered late if it arrives after the defined time threshold. For example, if the threshold is defined as 10 minutes, records arriving after the 10-minute threshold might be dropped.

Because records that arrive after the defined threshold might be dropped, selecting a threshold that meets your latency vs. correctness requirements is important. Choosing a smaller threshold results in records being emitted sooner but also means late records are more likely to be dropped. A larger threshold means a longer wait but possibly more completeness of data. Because of the larger state size, a larger threshold might also require additional computing resources. Because the threshold value depends on your data and processing requirements, testing and monitoring your processing is important to determine an optimal threshold.

You use the `withWatermark()` function in Python to define a watermark. In SQL, use the `WATERMARK` clause to define a watermark:

### Python

```python
withWatermark("timestamp", "3 minutes")
```

### SQL

```sql
WATERMARK timestamp DELAY OF INTERVAL 3 MINUTES
```
