---
id: "TOOLS/Databricks/MS_Learn/23_Developers/job_parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/job-parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure job parameters in Declarative Automation Bundles

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/job-parameters)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use bundle variables and job parameters together to configure Declarative Automation Bundles jobs for different environments and runtime requirements.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/job-parameters](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/job-parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Bundle variables and job parameters work together in Declarative Automation Bundles to allow you to override environment-specific defaults at runtime. Bundle variables are defined in configuration and are resolved during deployment. Job parameters are resolved when a job runs, so default values can be overridden without redeploying.

## Bundle variables or job parameters

Select whether to use variables or job parameters based on when values must change:

| If the value changes... | Use | Example |
| --- | --- | --- |
| Per environment (dev, staging, prod) | Bundle variables | Cluster size, warehouse ID |
| Per job run | Job parameters | Processing date, source table |
| Per task, when no job parameters exist | Task `base_parameters` | Task-specific file paths |

## Set job parameter defaults using variables

Databricks recommendeds using bundle variables as the defaults for job parameters. This gives you environment-specific defaults that can be overridden at runtime.

In the following example, the `catalog` parameter defaults to `biz_dev` for a dev deployment. It defaults to `biz_prod` for a prod deployment.

```yaml
# databricks.yml
variables:
  default_catalog:
    description: Environment-specific catalog
    default: dev_catalog

targets:
  dev:
    variables:
      default_catalog: biz_dev
  prod:
    variables:
      default_catalog: biz_prod

resources:
  jobs:
    etl_pipeline:
      name: etl_pipeline
      parameters:
        - name: catalog
          default: ${var.default_catalog}
        - name: processing_date
          default: '{{job.start_time.iso_date}}'
        - name: mode
          default: incremental
      tasks:
        - task_key: process_data
          notebook_task:
            notebook_path: ./notebooks/process.py
```

### Limitations

Bundle validation does not allow job-level `parameters` and task-level `base_parameters` in the same job. This restriction comes from the API. If you add a job-level `parameters` block, move all task-level `base_parameters` to the job level as well.

```yaml
resources:
  jobs:
    my_job:
      parameters:
        - name: catalog
          default: dev
        - name: schema
          default: default
      tasks:
        - task_key: task1
          notebook_task:
            notebook_path: ./notebook.py
```

If you need task-specific parameters and have no job-level `parameters` block, use `base_parameters` on the task. After you add any job-level parameters, move all task parameters to the job level.

## Override parameters at runtime

To override job parameter values when a job is run, pass new values:

### CLI

Use double hyphens (`--`) to indicate the command flags are job parameters. See [Pass job parameters](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#job-parameters)

```bash
databricks bundle run my_job -- --catalog=prod --mode=full_refresh
```

### REST API

```json
{
  "job_id": 123,
  "job_parameters": {
    "catalog": "prod",
    "mode": "full_refresh"
  }
}
```

### UI

1. Open the job in the Databricks workspace.
2. Click **Run now**.
3. Select the option to run with different parameters.

See [Run a job with different settings](<../07_Data_Engineering/run_now.md#with-different-params>).

## Troubleshooting

The following sections may help you resolve some common issues using job parameters.

### Parameter values don't change at runtime

Bundle variables are resolved at deploy time. If you need a value to be overridable at runtime, define it as a job parameter with the bundle variable as its default, not as a `${var.name}` reference in task code or task configuration. Once deployed, job parameter defaults can be overridden when run without redeploying.

### Parameters not available in notebook

If a job parameter is not available in a notebook, verify all of the following:

- Parameters are defined in the job `parameters` section.
- The notebook uses `dbutils.widgets.get("name")` to access each parameter.
- The parameter name matches exactly, including case.
- The bundle was redeployed after adding or renaming parameters.

## Additional resources

- [Parameterize jobs](<../07_Data_Engineering/parameters_60d125.md>)
- [Configure job parameters](<../07_Data_Engineering/job_parameters.md>)
- [Access parameter values from a task](<../07_Data_Engineering/parameter_use.md>)
- [Dynamic value references](<../07_Data_Engineering/dynamic_value_references/_index.md>)
- [Substitutions and variables in Declarative Automation Bundles](<variables/_index.md>)
