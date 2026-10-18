---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/de_agent/03_Capabilities"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/de-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Genie Code for pipeline development - Capabilities

[← Use Genie Code for pipeline development](<02_Use_Genie_Code_for_pipeline_develo.md>) · [Migrate from other ETL frameworks to Lakeflow pipelines →](<04_Migrate_from_other_ETL_frameworks.md>) · section 3/4 of [Use Genie Code for pipeline development](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Genie Code in the Lakeflow Pipelines Editor builds a pipeline end to end: it edits source files, runs updates, and fixes errors from one prompt.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/de-agent](https://learn.microsoft.com/en-us/azure/databricks/ldp/de-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie Code can help with most pipeline development tasks. Key capabilities include:

- **Data discovery**: Genie Code can search tables in the workspace to help you find the required data for a task.
- **Pipeline code edits**: Genie Code can create and edit multiple files at a time. It keeps you informed about which files it is changing and shows you the code diff in each file, so you can review the changes individually or all together at the end.
- **Pipeline execution**: Genie Code can run individual files, dry-run/run the pipeline, or do a full refresh. When Genie Code wants to proceed, it asks for your confirmation before doing so.
- **Understanding and improving pipeline behavior**: Genie Code can inspect datasets and pipeline outputs to help you understand what a pipeline is doing end-to-end and why. For example, it can summarize transformations, trace how data flows into downstream tables, and highlight unexpected changes in row counts or schemas. When it surfaces potential data quality issues, Genie Code can help you reason about their cause and suggest where and how to address them in the pipeline.

These capabilities support common use cases such as:

- **Authoring a new pipeline**: Genie Code can help with all steps of creating a new medallion architecture pipeline, from ingesting data, to standardizing and cleaning the data, to transforming and analyzing the data.
- **Explain a pipeline**: Genie Code can analyze and explain an existing pipeline to help you ramp up quickly.
- **Fix issues**: When you have errors, Genie Code can help diagnose and fix the problems, iterating through multiple files until the issue is resolved.
- **Fix incremental refresh**: When materialized views in your pipeline are refreshed using the full recompute strategy, Genie Code can diagnose the cause from the pipeline's [incrementalization insights](<../incremental_refresh/06_Incrementalization_insights.md#incrementalization-insights>), suggest and apply query improvements that make them better suited for incremental refresh, and flag hard blockers.
