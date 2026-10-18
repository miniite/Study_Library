---
id: "TOOLS/Databricks/MS_Learn/18_Compute/dependencies/06_Reset_the_environment_dependencies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure the serverless environment - Reset the environment dependencies

[← Select a serverless usage policy](<05_Select_a_serverless_usage_policy.md>) · [Configure environment for job tasks →](<07_Configure_environment_for_job_task.md>) · section 6/7 of [Configure the serverless environment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to manage the environment, dependencies, memory size, and serverless usage policy in your serverless notebooks and job tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your notebook is connected to serverless compute, Databricks automatically caches the content of the notebook's virtual environment. This means you generally don't need to reinstall the Python dependencies specified in the **Environment** side pane when you open an existing notebook, even if it has been disconnected due to inactivity.

Python virtual environment caching also applies to jobs. When a job runs, any task that shares the same set of dependencies as a completed task in the same run finishes faster, because the cache already contains the required dependencies.

Note

If you change the implementation of a custom Python package used in a job on serverless, you must also update its version number so that jobs can pick up the latest implementation.

To clear the environment cache and perform a fresh install of the dependencies specified in the **Environment** side pane of a notebook attached to serverless compute, click the arrow next to **Apply** and then click **Reset to defaults**.

If you install packages that break or change the core notebook or Apache Spark environment, remove the offending packages and then reset the environment. Starting a new session does not clear the entire environment cache.
