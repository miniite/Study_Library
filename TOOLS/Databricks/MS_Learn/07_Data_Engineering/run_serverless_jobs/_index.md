---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/run_serverless_jobs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run your Lakeflow Jobs with serverless compute for workflows

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs)

<!-- explainer:start -->
> **From Microsoft Learn** - Run Lakeflow Jobs on serverless compute for workflows: Azure Databricks manages and scales compute, with autoscaling and Photon enabled automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs](https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Serverless compute for workflows lets you run your job without configuring and deploying infrastructure. With serverless compute, you focus on implementing your data processing and analysis pipelines, and Azure Databricks efficiently manages compute resources, including optimizing and scaling compute for your workloads. Autoscaling and [Photon](<../../18_Compute/photon.md>) are automatically enabled for the compute resources that run your job.

Serverless compute for workflows automatically and continuously optimizes infrastructure, such as instance types, memory, and processing engines, to ensure the best performance based on the specific processing requirements of your workloads.

Databricks automatically upgrades the Databricks Runtime version to support enhancements and upgrades to the platform while ensuring the stability of your jobs. To see the current Databricks Runtime version used by serverless compute for workflows, see [Serverless compute release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/).

Because cluster creation permission is not required, all workspace users can use serverless compute to run their workflows.

This page describes using the Lakeflow Jobs UI to create and run jobs that use serverless compute. You can also automate creating and running jobs that use serverless compute with the Jobs API, Declarative Automation Bundles, and the Databricks SDK for Python.

- To learn about using the Jobs API to create and run jobs that use serverless compute, see [Jobs](https://docs.databricks.com/api/workspace/jobs) in the REST API reference.
- To learn about using Declarative Automation Bundles to create and run jobs that use serverless compute, see [Develop a job with Declarative Automation Bundles](<../../23_Developers/jobs_tutorial/_index.md>).
- To learn about using the Databricks SDK for Python to create and run jobs that use serverless compute, see [Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>).

## Sections (read in order)

1. [Requirements + Create a job using serverless compute](<01_Requirements_Create_a_job_using_se.md>)
2. [Select a serverless usage policy](<02_Select_a_serverless_usage_policy.md>)
3. [Select a performance mode](<03_Select_a_performance_mode.md>)
4. [View query details for job runs](<04_View_query_details_for_job_runs.md>)
