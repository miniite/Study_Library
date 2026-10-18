---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_job"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure and edit Lakeflow Jobs

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job)

<!-- explainer:start -->
> **From Microsoft Learn** - Create, configure, and edit Lakeflow Jobs in the workspace UI: set schedules and triggers, control flow, parameters, tags, compute, and concurrency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job](https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create and run a job using the Jobs UI, or developer tools such as the Databricks CLI or the REST API. Using the UI or API, you can repair and rerun a failed or canceled job. This article shows how to create, configure, and edit jobs using the **Jobs & Pipelines** workspace UI. For information about other tools, see the following:

- To learn about using the Databricks CLI to create and run jobs, see [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).
- To learn about using the Jobs API to create and run jobs, see [Jobs](https://docs.databricks.com/api/workspace/jobs) in the REST API reference.
- If you prefer an infrastructure-as-code (IaC) approach to configuring jobs, you can use Declarative Automation Bundles. To learn about using bundles to configure and orchestrate your jobs, see [Declarative Automation Bundles](<../../23_Developers/bundles_ac2b9f.md>).
- To learn how to run and schedule jobs directly in a Databricks notebook, see [Create and manage scheduled notebook jobs](<../../20_Notebooks/schedule_notebook_jobs.md>).

Tip

To view a job as YAML, click the kebab menu to the left of **Run now** for the job and then click **Switch to code version (YAML)**.

## Sections (read in order)

1. [Minimum configuration for a job + Create a new job](<01_Minimum_configuration_for_a_job_Cr.md>)
2. [Add tags to a job](<02_Add_tags_to_a_job.md>)
3. [Rename, clone, or delete a job](<03_Rename_clone_or_delete_a_job.md>)
4. [Configure thresholds for job run duration or streaming backlog metrics](<04_Configure_thresholds_for_job_run_d.md>)
5. [Enable queueing of job runs](<05_Enable_queueing_of_job_runs.md>)
