---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/07_DataFrameReader_options_Kafka"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameReader options - Kafka

[← DataFrameReader options - JSON](<06_DataFrameReader_options_JSON.md>) · [DataFrameReader options - ORC →](<08_DataFrameReader_options_ORC.md>) · section 7/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For the full list of Kafka reader options, see [DataStreamReader Kafka options](#stream-reader-kafka). The following options apply only to batch reads using `spark.read.format("kafka")`.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `endingOffsets` | `latest` | `latest`, or a JSON offset string | Where to stop reading. In the JSON string, `-1` is the latest offset. `-2`, which is the earliest offset, is not allowed as an ending offset. This is an example JSON offset string: `{"topicA":{"0":50,"1":-1}}`. |
| `endingOffsetsByTimestamp` | None | A JSON timestamp string | Per-partition ending offsets specified as timestamps in milliseconds. For example: `{"topicA":{"0":2000,"1":3000}}`. |
| `endingTimestamp` | None | Positive integers or `0` | Global ending timestamp in milliseconds applied to all partitions. |
