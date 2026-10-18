---
id: "TOOLS/Databricks/MS_Learn/18_Compute/streaming/06_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Streaming on serverless compute - Limitations

[← Workloads that are not streaming pipelines](<05_Workloads_that_are_not_streaming_p.md>) · [overview ↑](<_index.md>) · section 6/6 of [Streaming on serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Choose the right serverless product for streaming workloads on Databricks, including continuous pipelines, incremental ingestion, and managed connectors.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Serverless compute imposes the following streaming constraints. None of them prevent the workloads above when paired with the right product.

- Time-based Structured Streaming triggers (`Trigger.ProcessingTime(interval)` and `Trigger.Continuous(interval)`) are not supported in serverless notebooks or jobs. Use Lakeflow pipelines in continuous mode for always-on streams, or `Trigger.AvailableNow()` for triggered runs. See [Streaming limitations](<../limitations/_index.md>).
- Streaming queries without an explicit trigger fail with `INFINITE_STREAMING_TRIGGER_NOT_SUPPORTED`. Apache Spark defaults to `Trigger.ProcessingTime("0 seconds")`, which is not supported on serverless compute. Always set `Trigger.AvailableNow()` on every streaming query, or use Lakeflow pipelines in continuous mode.
- All limitations for streaming on standard access mode also apply to serverless compute. See [Streaming limitations](<../standard_limitations/_index.md>).

## Next steps

- Configure [a serverless pipeline](<../../07_Data_Engineering/serverless.md>)
- Run [Lakeflow Jobs on serverless compute](<../../07_Data_Engineering/run_serverless_jobs/_index.md>)
- Explore [Lakeflow Connect connector concepts](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/)
