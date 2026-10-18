---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/expectations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage data quality with pipeline expectations

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations)

<!-- explainer:start -->
> **From Microsoft Learn** - Expectations in Lakeflow pipelines apply SQL constraints that validate data as it flows through a pipeline, and can warn, drop, or fail on invalid records.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations](https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use expectations to apply quality constraints that validate data as it flows through ETL pipelines. Expectations provide greater insight into data quality metrics and allow you to fail updates or drop records when detecting invalid records.

For advanced use cases and recommended best practices, see [Expectation recommendations and advanced patterns](<../expectation_patterns/_index.md>).

![Pipeline expectations flow graph](<../../_media/expectations_flow_graph_2c5484_0529b3.png>)

## Sections (read in order)

1. [What are expectations?](<01_What_are_expectations.md>)
2. [Expectation tracking metrics](<02_Expectation_tracking_metrics.md>)
3. [Fail on invalid records](<03_Fail_on_invalid_records.md>)
4. [Manage multiple expectations](<04_Manage_multiple_expectations.md>)
5. [Limitations](<05_Limitations.md>)
