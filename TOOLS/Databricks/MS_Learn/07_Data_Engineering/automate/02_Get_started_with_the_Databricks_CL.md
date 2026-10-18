---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/automate/02_Get_started_with_the_Databricks_CL"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/automate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate job creation and management - Get started with the Databricks CLI

[← Compare tools](<01_Compare_tools.md>) · [Get started with the Databricks SDK →](<03_Get_started_with_the_Databricks_SD.md>) · section 2/5 of [Automate job creation and management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Automate Lakeflow Jobs creation and management with the Databricks CLI, the Databricks SDKs, and the REST API, and view existing jobs as code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/automate](https://learn.microsoft.com/en-us/azure/databricks/jobs/automate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To install and configure authentication for the Databricks CLI, see [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) and [Authentication for the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication).

The Databricks CLI has command groups for Databricks features, including one for jobs, that contain a set of related commands, which can also contain subcommands. The `jobs` command group enables you to manage your jobs and job runs with actions such as `create`, `delete` and `get`. Because the CLI wraps the Databricks REST API, most CLI commands map to a REST API request. For example, `databricks jobs get` maps to `GET/api/2.2/jobs/get`.

To output more detailed usage and syntax information for the jobs command group, an individual command, or subcommand, use the `h` flag:

- `databricks jobs -h`
- `databricks jobs <command-name> -h`
- `databricks jobs <command-name> <subcommand-name> -h`

### Example: Retrieve a job using the CLI

To print information about an individual job in a workspace, run the following command:

```bash
$ databricks jobs get <job-id>

databricks jobs get 478701692316314
```

This command returns JSON:

```json
{
  "created_time": 1730983530082,
  "creator_user_name": "someone@example.com",
  "job_id": 478701692316314,
  "run_as_user_name": "someone@example.com",
  "settings": {
    "email_notifications": {
      "no_alert_for_skipped_runs": false
    },
    "format": "MULTI_TASK",
    "max_concurrent_runs": 1,
    "name": "job_name",
    "tasks": [
      {
        "email_notifications": {},
        "notebook_task": {
          "notebook_path": "/Workspace/Users/someone@example.com/directory",
          "source": "WORKSPACE"
        },
        "run_if": "ALL_SUCCESS",
        "task_key": "success",
        "timeout_seconds": 0,
        "webhook_notifications": {}
      },
      {
        "depends_on": [
          {
            "task_key": "success"
          }
        ],
        "disable_auto_optimization": true,
        "email_notifications": {},
        "max_retries": 3,
        "min_retry_interval_millis": 300000,
        "notebook_task": {
          "notebook_path": "/Workspace/Users/someone@example.com/directory",
          "source": "WORKSPACE"
        },
        "retry_on_timeout": false,
        "run_if": "ALL_SUCCESS",
        "task_key": "fail",
        "timeout_seconds": 0,
        "webhook_notifications": {}
      }
    ],
    "timeout_seconds": 0,
    "webhook_notifications": {}
  }
}
```

### Example: Create a job using the CLI

The following example uses the Databricks CLI to create a job. This job contains a single job task that runs the specified notebook. This notebook has a dependency on a specific version of the `wheel` PyPI package. To run this task, the job temporarily creates a cluster that exports an environment variable named `PYSPARK_PYTHON`. After the job runs, the cluster is terminated.

1. Copy and paste the following JSON into a file. You can access the JSON format of any existing job by selecting the **View JSON** option from the job page UI.

   ```json
   {
     "name": "My hello notebook job",
     "tasks": [
       {
         "task_key": "my_hello_notebook_task",
         "notebook_task": {
           "notebook_path": "/Workspace/Users/someone@example.com/hello",
           "source": "WORKSPACE"
         }
       }
     ]
   }
   ```
2. Run the following command, replacing `<file-path>` with the path and name of the file that you just created.

   ```bash
   databricks jobs create --json @<file-path>
   ```

### Run a job using the CLI

There are three ways to run your job when using the command line.

- **Scheduled**. If the job definition (in JSON) includes a schedule, like the following example, then the job runs automatically on the schedule.

  ```json
    "schedule": {
    "quartz_cron_expression": "46 0 9 * * ?",
    "timezone_id": "America/Los_Angeles",
    "pause_status": "UNPAUSED"
  },
  "max_concurrent_runs": 1,
  ```
- **Trigger with `run-now`**. The `databricks jobs run-now` CLI command triggers a run for a job that you have already created.
- **Trigger with `submit`**. The `databricks jobs submit` CLI command takes a job definition and triggers a run for the job.

  With `submit`, the job is not saved, and isn't visible in the UI. It runs once, and when it is done, it no longer exists as a job.

  Because they are not saved, submitted jobs can't be auto-optimized for serverless compute in case of failure. If your job fails, you may want to use classic compute to specify the compute needs for the job. Or use `jobs create` and `jobs run-now` to create and run the job.
