---
id: "TOOLS/Databricks/MS_Learn/23_Developers/examples_aa3d9c/03_Job_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bundle configuration examples - Job configuration

[← Dashboard configuration](<02_Dashboard_configuration.md>) · [Pipeline configuration →](<04_Pipeline_configuration.md>) · section 3/4 of [Bundle configuration examples](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Find bundle configuration examples for common bundle use cases and features, including jobs and pipelines running on serverless.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/examples](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section contains job configuration examples. For job configuration details, see [job](<../resources/37_job.md#job>).

### Job that uses serverless compute

Declarative Automation Bundles support jobs that run on [serverless compute](<../../18_Compute/serverless.md>). See [Run your Lakeflow Jobs with serverless compute for workflows](<../../07_Data_Engineering/run_serverless_jobs/_index.md>). To configure this, you can either omit the `clusters` setting for a job with a notebook task, or you can specify an environment as shown in the examples below. For Python script, Python wheel, and dbt tasks, `environment_key` is required for serverless compute. See [environment\_key](https://docs.databricks.com/api/workspace/jobs/create#tasks-environment_key).

```yaml
# A serverless job (no cluster definition)
resources:
  jobs:
    serverless_job_no_cluster:
      name: serverless_job_no_cluster

      email_notifications:
        on_failure:
          - someone@example.com

      tasks:
        - task_key: notebook_task
          notebook_task:
            notebook_path: ../src/notebook.ipynb
```

```yaml
# A serverless job (environment spec)
resources:
  jobs:
    serverless_job_environment:
      name: serverless_job_environment

      tasks:
        - task_key: task
          spark_python_task:
            python_file: ../src/main.py

          # The key that references an environment spec in a job.
          # https://docs.databricks.com/api/workspace/jobs/create#tasks-environment_key
          environment_key: default

      # A list of task execution environment specifications that can be referenced by tasks of this job.
      environments:
        - environment_key: default

          # Full documentation of this spec can be found at:
          # https://docs.databricks.com/api/workspace/jobs/create#environments-spec
          spec:
            environment_version: '2'
            dependencies:
              - my-library
```

### Job with multiple wheel files

The following example configurations defines a bundle that contains a job with multiple `*.whl` files.

```yaml
# job.yml
resources:
  jobs:
    example_job:
      name: 'Example with multiple wheels'
      tasks:
        - task_key: task

          spark_python_task:
            python_file: ../src/call_wheel.py

          libraries:
            - whl: ../my_custom_wheel1/dist/*.whl
            - whl: ../my_custom_wheel2/dist/*.whl

          new_cluster:
            node_type_id: i3.xlarge
            num_workers: 0
            spark_version: 14.3.x-scala2.12
            spark_conf:
              'spark.databricks.cluster.profile': 'singleNode'
              'spark.master': 'local[*, 4]'
            custom_tags:
              'ResourceClass': 'SingleNode'
```

```yaml
# databricks.yml
bundle:
  name: job_with_multiple_wheels

include:
  - ./resources/job.yml

workspace:
  host: https://myworkspace.cloud.databricks.com

artifacts:
  my_custom_wheel1:
    type: whl
    build: poetry build
    path: ./my_custom_wheel1

  my_custom_wheel2:
    type: whl
    build: poetry build
    path: ./my_custom_wheel2

targets:
  dev:
    default: true
    mode: development
```

### Job with parameters

The following example configuration defines a job with parameters. For more information about parameterizing jobs, see [Parameterize jobs](<../../07_Data_Engineering/parameters_60d125.md>).

```yaml
resources:
  jobs:
    job_with_parameters:
      name: job_with_parameters

      tasks:
        - task_key: task_a
          spark_python_task:
            python_file: ../src/file.py
            parameters:
              - '--param1={{ job.parameters.param1 }}'
              - '--param2={{ job.parameters.param2 }}'

          new_cluster:
            node_type_id: i3.xlarge
            num_workers: 1
            spark_version: 14.3.x-scala2.12

      parameters:
        - name: param1
          default: value1
        - name: param2
          default: value1
```

These parameters can be set at runtime by [passing job parameters](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#job-parameters) to `bundle run`, for example:

```bash
databricks bundle run -- --param1=value2 --param2=value2
```

### Job that uses a requirements.txt file

The following example configuration defines a job that uses a requirements.txt file.

```yaml
resources:
  jobs:
    job_with_requirements_txt:
      name: 'Example job that uses a requirements.txt file'
      tasks:
        - task_key: task
          job_cluster_key: default
          spark_python_task:
            python_file: ../src/main.py
          libraries:
            - requirements: /Workspace/${workspace.file_path}/requirements.txt
```

### Job on a schedule

The following examples show configuration for jobs that run on a schedule. For information about job schedules and triggers, see [Automate jobs with schedules and triggers](<../../07_Data_Engineering/triggers.md>).

This configuration defines a job that runs daily at a specified time:

```yaml
resources:
  jobs:
    my-notebook-job:
      name: my-notebook-job
      tasks:
        - task_key: my-notebook-task
          notebook_task:
            notebook_path: ./my-notebook.ipynb
      schedule:
        quartz_cron_expression: '0 0 8 * * ?' # daily at 8am
        timezone_id: UTC
        pause_status: UNPAUSED
```

In this configuration, the job runs one week after the job was last run:

```yaml
resources:
  jobs:
    my-notebook-job:
      name: my-notebook-job
      tasks:
        - task_key: my-notebook-task
          notebook_task:
            notebook_path: ./my-notebook.ipynb
      trigger:
        pause_status: UNPAUSED
        periodic:
          interval: 1
          unit: WEEKS
```
