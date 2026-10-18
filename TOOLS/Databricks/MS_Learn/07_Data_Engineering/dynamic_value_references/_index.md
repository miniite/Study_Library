---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/dynamic_value_references"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dynamic value references

**Learn page, split into 5 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references)

<!-- explainer:start -->
> **From Microsoft Learn** - Use dynamic value references in Lakeflow Jobs to pass job run context, such as the job ID, run ID, start time, parameters, and task state, into a job's tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references](https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

*Dynamic value references* describe a collection of variables available when configuring jobs and tasks. Use dynamic value references to configure conditional statements for tasks or to pass information as parameters or arguments.

Dynamic value references include information such as:

- Configured values for the job, including the job name, task names, and trigger type.
- Generated metadata about the job, including the job ID, the run ID, and the job run start time.
- Information about how many repair attempts a job has made or retries a task has run.
- The result state for a specified task.
- Values configured using job parameters, task parameters, or set using task values.

To learn how each task type retrieves parameter values, see [Access parameter values from a task](<../parameter_use.md>).

## Sections (read in order)

1. [Use dynamic value references](<01_Use_dynamic_value_references.md>)
2. [Supported value references](<02_Supported_value_references.md>)
3. [Options for date and time values](<03_Options_for_date_and_time_values.md>)
4. [SQL output options](<04_SQL_output_options.md>)
5. [Deprecated dynamic value references](<05_Deprecated_dynamic_value_reference.md>)
