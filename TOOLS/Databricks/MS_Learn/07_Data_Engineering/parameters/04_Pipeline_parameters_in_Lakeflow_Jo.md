---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/parameters/04_Pipeline_parameters_in_Lakeflow_Jo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use parameters with pipelines - Pipeline parameters in Lakeflow Jobs

[← Reference parameters in SQL source code](<03_Reference_parameters_in_SQL_source.md>) · [Caveats and known limitations →](<05_Caveats_and_known_limitations.md>) · section 4/6 of [Use parameters with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Parameterize Lakeflow pipeline code so a single pipeline can run against different catalogs, schemas, or tables without editing the source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters](https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you schedule a pipeline as a [pipeline task](<../pipeline/_index.md>) in a job, the task can supply parameters that override the pipeline's defaults. Parameter values can use [dynamic value references](<../dynamic_value_references/_index.md>) to inject job-run-time values such as `{{job.trigger.time.iso_date}}` or `{{job.parameters.region}}`. To reference a value set by an upstream task, use `{{tasks.<task_name>.values.<value_name>}}`. See [Use task values to pass information between tasks](<../task_values.md>).

Lakeflow Jobs also pushes all job parameters down to pipeline tasks automatically, the same way it pushes them down to notebook and SQL tasks. The pipeline source code can reference any pushed-down value with named parameter syntax. Declaring a parameter in pipeline settings is optional and only sets a default for runs without an override.
