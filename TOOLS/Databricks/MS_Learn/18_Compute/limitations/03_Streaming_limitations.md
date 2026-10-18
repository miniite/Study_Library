---
id: "TOOLS/Databricks/MS_Learn/18_Compute/limitations/03_Streaming_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serverless compute limitations - Streaming limitations

[← Data access and storage](<02_Data_access_and_storage.md>) · [Notebooks limitations →](<04_Notebooks_limitations.md>) · section 3/7 of [Serverless compute limitations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn about the current limitations of serverless compute for notebooks and jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Serverless compute supports the following [Structured Streaming triggers](<../../22_Apache_Spark/triggers.md>):

- `Trigger.AvailableNow()`. Databricks recommends this trigger mode for serverless compute.
- `Trigger.Once()`. This deprecated mode is supported but not recommended.

The following triggers are not supported on serverless compute:

- `Trigger.Continuous(interval)`.
- `Trigger.ProcessingTime(interval)`.
  - By default, if you don't specify a trigger mode, Apache Spark sets the trigger to `Trigger.ProcessingTime("0 seconds")`. You must set a supported trigger on serverless compute.

If you attempt to use an unsupported trigger, the query raises an error [`INFINITE_STREAMING_TRIGGER_NOT_SUPPORTED`](https://learn.microsoft.com/en-us/azure/databricks/error-messages/error-classes#infinite_streaming_trigger_not_supported).

For continuous streaming workloads, use [Triggered vs. continuous pipeline mode](<../../07_Data_Engineering/pipeline_mode.md>) in continuous mode on serverless, or use `Trigger.AvailableNow()` in a [Run jobs continuously](<../../07_Data_Engineering/continuous.md>).

For a decision guide that maps streaming use cases to the right serverless product, see [Streaming on serverless compute](<../streaming/_index.md>).

All limitations for streaming on standard access mode also apply. See [Streaming limitations](<../standard_limitations/_index.md>).
