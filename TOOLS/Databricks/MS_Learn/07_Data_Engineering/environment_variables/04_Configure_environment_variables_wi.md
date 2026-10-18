---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/environment_variables/04_Configure_environment_variables_wi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/environment-variables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure environment variables for serverless jobs - Configure environment variables with the Jobs API

[← Use secrets](<03_Use_secrets.md>) · [overview ↑](<_index.md>) · section 4/4 of [Configure environment variables for serverless jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to configure environment variables for application code that runs in serverless Lakeflow Jobs tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/environment-variables](https://learn.microsoft.com/en-us/azure/databricks/jobs/environment-variables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `environment_variables` field in a [`POST /api/2.2/jobs/create`](https://docs.databricks.com/api/workspace/jobs/create) request to define environment variable entries. Set `environment_variables_key` on each task that uses an entry.

Before running the following example, create the `service-token` secret in the `production` scope and grant the job's **Run as** identity access to it. See [Use secrets](#use-secrets). The example defines separate environment variable entries for a notebook task and a JAR task. Each entry uses `spec.variables` for inline values and `spec.files` for file paths. Each task selects its entry with `environment_variables_key`:

```json
{
  "name": "serverless-environment-variables-example",
  "tasks": [
    {
      "task_key": "process_orders",
      "notebook_task": {
        "notebook_path": "/Workspace/Shared/process-orders"
      },
      "environment_key": "default",
      "environment_variables_key": "production"
    },
    {
      "task_key": "summarize",
      "spark_jar_task": {
        "main_class_name": "com.company.main"
      },
      "environment_key": "summary_env",
      "environment_variables_key": "summary_vars"
    }
  ],
  "environments": [
    {
      "environment_key": "default",
      "spec": {
        "environment_version": "5",
        "dependencies": []
      }
    },
    {
      "environment_key": "summary_env",
      "spec": {
        "environment_version": "5",
        "java_dependencies": ["/Volumes/company/default/prod/summarize.jar"]
      }
    }
  ],
  "environment_variables": [
    {
      "environment_variables_key": "production",
      "spec": {
        "variables": {
          "APP_ENV": "production",
          "REGION": "us-west-2",
          "SERVICE_TOKEN": "{{secrets/production/service-token}}"
        },
        "files": ["/Volumes/company/default/prod/execution.env", "/Volumes/company/default/prod/format.env"]
      }
    },
    {
      "environment_variables_key": "summary_vars",
      "spec": {
        "variables": {
          "APP_ENV": "production",
          "LOG_LEVEL": "INFO",
          "LOG_FILE": "service.log"
        },
        "files": ["/Volumes/company/default/prod/format.env"]
      }
    }
  ]
}
```

You can also configure environment variable entries with the [Update a job](https://docs.databricks.com/api/workspace/jobs/update), [Overwrite all settings for a job](https://docs.databricks.com/api/workspace/jobs/reset), and [Submit a one-time run](https://docs.databricks.com/api/workspace/jobs/submit) operations.

## Read environment variables in application code

Application code reads configured variables from the process environment.

### Python

```python
import os

app_environment = os.environ["APP_ENV"]
region = os.environ["REGION"]
```

### Scala

```scala
val appEnvironment = sys.env("APP_ENV")
val region = sys.env("REGION")
```

## Additional resources

- [Run your Lakeflow Jobs with serverless compute for workflows](<../run_serverless_jobs/_index.md>)
- [Configure the serverless environment](<../../18_Compute/dependencies/_index.md>)
- [Secret management](<../../26_Security_compliance/secrets/_index.md>)
