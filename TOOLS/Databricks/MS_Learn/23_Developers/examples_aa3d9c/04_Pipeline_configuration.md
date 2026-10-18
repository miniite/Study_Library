---
id: "TOOLS/Databricks/MS_Learn/23_Developers/examples_aa3d9c/04_Pipeline_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bundle configuration examples - Pipeline configuration

[← Job configuration](<03_Job_configuration.md>) · [overview ↑](<_index.md>) · section 4/4 of [Bundle configuration examples](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Find bundle configuration examples for common bundle use cases and features, including jobs and pipelines running on serverless.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/examples](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section contains pipeline configuration examples. For pipeline configuration information, see [pipeline](<../resources/58_pipeline.md#pipeline>).

### Pipeline that uses serverless compute

Declarative Automation Bundles support pipelines that run on [serverless compute](<../../18_Compute/serverless.md>). To configure this, set the pipeline `serverless` setting to `true`. The following example configuration defines a pipeline that runs on serverless compute with dependencies installed, and a job that triggers a refresh of the pipeline every hour.

```yaml
# A pipeline that runs on serverless compute
resources:
  pipelines:
    my_pipeline:
      name: my_pipeline
      target: ${bundle.environment}
      serverless: true
      environment:
        dependencies:
          - 'dist/*.whl'
      catalog: users
      libraries:
        - notebook:
            path: ../src/my_pipeline.ipynb

      configuration:
        bundle.sourcePath: /Workspace/${workspace.file_path}/src
```

```yaml
# This defines a job to refresh a pipeline that is triggered every hour
resources:
  jobs:
    my_job:
      name: my_job

      # Run this job once an hour.
      trigger:
        periodic:
          interval: 1
          unit: HOURS

      email_notifications:
        on_failure:
          - someone@example.com

      tasks:
        - task_key: refresh_pipeline
          pipeline_task:
            pipeline_id: ${resources.pipelines.my_pipeline.id}
```
