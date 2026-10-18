---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/automate/03_Get_started_with_the_Databricks_SD"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/automate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate job creation and management - Get started with the Databricks SDK

[← Get started with the Databricks CLI](<02_Get_started_with_the_Databricks_CL.md>) · [Get started with the Databricks REST API →](<04_Get_started_with_the_Databricks_RE.md>) · section 3/5 of [Automate job creation and management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Automate Lakeflow Jobs creation and management with the Databricks CLI, the Databricks SDKs, and the REST API, and view existing jobs as code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/automate](https://learn.microsoft.com/en-us/azure/databricks/jobs/automate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks provides SDKs that allow you to automate operations using popular programming languages such as Python, Java, and Go. This section shows you how to get started using the Python SDK to create and manage jobs on Databricks.

You can use the Databricks SDK from your Databricks notebook or from your local development machine. If you are using your local development machine, ensure you first complete [Get started with the Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>).

Note

If you are developing from a Databricks notebook and are using a cluster that uses Databricks Runtime 12.2 LTS and below, you must install the Databricks SDK for Python first. See [Install or upgrade the Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>).

### Example: Create a job using the Python SDK

The following example notebook code creates a job that runs an existing notebook. It retrieves the existing notebook's path and related job settings with prompts.

First, make sure that the correct version of the SDK has been installed:

```python
%pip install --upgrade databricks-sdk==0.74.0
%restart_python
```

Next, to create a job with a notebook task, run the following, answering the prompts:

```python
from databricks.sdk.service.jobs import JobSettings as Job
from databricks.sdk import WorkspaceClient

job_name            = input("Provide a short name for the job, for example, my-job: ")
notebook_path       = input("Provide the workspace path of the notebook to run, for example, /Users/someone@example.com/my-notebook: ")
task_key            = input("Provide a unique key to apply to the job's tasks, for example, my-key: ")

test_sdk = Job.from_dict(
   {
       "name": job_name ,
       "tasks": [
           {
               "task_key": task_key,
               "notebook_task": {
                   "notebook_path": notebook_path,
                   "source": "WORKSPACE",
               },
           },
       ],
   }
)

w = WorkspaceClient()
j = w.jobs.create(**test_sdk.as_shallow_dict())

print(f"View the job at {w.config.host}/#job/{j.job_id}\n")
```

### Run a job using the Python SDK

There are three ways to run a job when using the API.

- **Scheduled**. If the job definition (in JSON) includes a schedule, like the following example, then the job runs automatically on the schedule.

  ```json
    "schedule": {
    "quartz_cron_expression": "46 0 9 * * ?",
    "timezone_id": "America/Los_Angeles",
    "pause_status": "UNPAUSED"
  },
  "max_concurrent_runs": 1,
  ```
- **Trigger with `run-now`**. The `jobs.run_now` API triggers a run for a job that you have already created.
- **Trigger with `submit`**. The `jobs.runs.submit` API takes a job definition and triggers a run for the job.

  With `submit`, the job is not saved, and isn't visible in the UI. It runs once, and when it is done, it no longer exists as a job.

  Because they are not saved, submitted jobs can't be auto-optimized for serverless compute in case of failure. If your job fails, you may want to use classic compute to specify the compute needs for the job. Or use `jobs.create` and `jobs.run_now` to create and run the job.
