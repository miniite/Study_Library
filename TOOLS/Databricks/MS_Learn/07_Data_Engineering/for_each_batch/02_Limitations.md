---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/for_each_batch/02_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/for-each-batch"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use ForEachBatch to write to arbitrary data sinks in pipelines - Limitations

[← When to use a ForEachBatch sink](<01_When_to_use_a_ForEachBatch_sink.md>) · [Examples →](<03_Examples.md>) · section 2/4 of [Use ForEachBatch to write to arbitrary data sinks in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use the ForEachBatch sink in Lakeflow pipelines to process streaming data in micro-batches with custom Python logic, and write to one or more arbitrary sinks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/for-each-batch](https://learn.microsoft.com/en-us/azure/databricks/ldp/for-each-batch); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **No housekeeping for ForEachBatch**: Because your custom Python code may write data anywhere, the pipeline cannot clean up or track that data. You must handle your own data management or retention policies for the destinations you write to.
- **Metrics in micro-batch**: Pipelines collect streaming metrics, but some scenarios can cause incomplete or unusual metrics when using ForEachBatch. This is due to the underlying flexibility of ForEachBatch which makes tracking data flow and rows difficult for the system.
- **Supporting writing to multiple destinations without multiple reads**: Some customers may use ForEachBatch to read from a source one time and then write to multiple destinations. To accomplish this, you must include `df.persist` or `df.cache` inside your ForEachBatch function. Using these options, Azure Databricks attempts to read the data only a single time. Without these options your query results in multiple reads. *This is not included in the following code examples.*
- **Using with Databricks Connect**: If your pipeline runs on Databricks Connect, `foreachBatch` user-defined functions (UDF) must be serializable and cannot use `dbutils`. The pipeline raises warnings if it detects a non-serializable UDF, but does not fail the pipeline.
- **Non-serializable logic**: Code referencing local objects, classes, or unpickleable resources can break in Databricks Connect contexts. Use pure Python modules and confirm that references (for example, `dbutils`) are not used if Databricks Connect is a requirement.
