---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/pipeline"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline task for jobs

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/pipeline)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure a pipeline task in a Lakeflow Job to run a pipeline as part of a workflow, on a schedule, or continuously with a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/pipeline](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/pipeline); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakeflow Jobs provides a procedural approach to defining relationships between *tasks*. Lakeflow pipelines provide a declarative approach to defining relationships between *datasets* and *transformations*. Schedule a pipeline to run as a task in a job, using the Jobs UI, the Lakeflow pipelines UI, or SQL.

A pipeline task runs its pipeline in one of two ways, depending on the job's schedule:

- In a triggered or scheduled job, the pipeline task starts a single update and stops when the update completes.
- In a continuous job, the pipeline task runs the pipeline continuously. The job's schedule determines the execution mode, so the pipeline runs continuously even if its own **Pipeline mode** setting is triggered. See [Run a pipeline continuously with a continuous job](#continuous-pipeline).

To learn more about triggered and continuous pipelines, see [Triggered vs. continuous pipeline mode](<../pipeline_mode.md>).

## Sections (read in order)

1. [Configure a pipeline task with the Jobs UI](<01_Configure_a_pipeline_task_with_the.md>)
2. [Run a pipeline continuously with a continuous job](<02_Run_a_pipeline_continuously_with_a.md>)
3. [Schedule a pipeline with the pipeline UI](<03_Schedule_a_pipeline_with_the_pipel.md>)
