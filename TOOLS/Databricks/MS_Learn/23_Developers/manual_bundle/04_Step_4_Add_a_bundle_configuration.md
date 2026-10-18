---
id: "TOOLS/Databricks/MS_Learn/23_Developers/manual_bundle/04_Step_4_Add_a_bundle_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a bundle manually - Step 4: Add a bundle configuration file to the project

[← Step 3: Add a bundle configuration schema file to the project](<03_Step_3_Add_a_bundle_configuration.md>) · [Step 6: Deploy the local project to the remote workspace →](<05_Step_6_Deploy_the_local_project_to.md>) · section 4/6 of [Create a bundle manually](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Create a bundle from scratch.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you define how to deploy and run the two notebooks. For this demo, you want to use an Azure Databricks job to run the first notebook and then the second notebook. Because the first notebook saves the data and the second notebook queries the saved data, you want the first notebook to finish running before the second notebook starts. You model these objectives in a bundle configuration file in your project.

1. From the directory's root, create the bundle configuration file, a file named `databricks.yml`.
2. Add the following code to the `databricks.yml` file, replacing `<workspace-url>` with your [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`. This URL must match the one in your `.databrickscfg` file:

Tip

The first line, starting with `# yaml-language-server`, is required only if your IDE supports it. See Step 3 earlier for details.

```yaml
# yaml-language-server: $schema=bundle_config_schema.json
bundle:
  name: baby-names

resources:
  jobs:
    retrieve-filter-baby-names-job:
      name: retrieve-filter-baby-names-job
      job_clusters:
        - job_cluster_key: common-cluster
          new_cluster:
            spark_version: 12.2.x-scala2.12
            node_type_id: Standard_DS3_v2
            num_workers: 1
      tasks:
        - task_key: retrieve-baby-names-task
          job_cluster_key: common-cluster
          notebook_task:
            notebook_path: ./retrieve-baby-names.py
        - task_key: filter-baby-names-task
          depends_on:
            - task_key: retrieve-baby-names-task
          job_cluster_key: common-cluster
          notebook_task:
            notebook_path: ./filter-baby-names.py

targets:
  development:
    workspace:
      host: <workspace-url>
```

For customizing jobs, the mappings in a job declaration correspond to the request payload, expressed in YAML format, of the create job operation as documented in [POST /api/2.1/jobs/create](https://docs.databricks.com/api/workspace/jobs/create) in the REST API reference.

Tip

You can define, combine, and override the settings for new job clusters in bundles by using the techniques described in [Override with target settings](<../overrides/_index.md>).

## Step 5: Validate the project's bundle configuration file

In this step, you check whether the bundle configuration is valid.

1. Use the Databricks CLI to run the `bundle validate` command, as follows:

   ```bash
   databricks bundle validate
   ```
2. If a summary of the bundle configuration is returned, then the validation succeeded. If any errors are returned, fix the errors, and then repeat this step.

If you make any changes to your bundle after this step, you should repeat this step to check whether your bundle configuration is still valid.
