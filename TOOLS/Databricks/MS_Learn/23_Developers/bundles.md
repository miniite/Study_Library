---
id: "TOOLS/Databricks/MS_Learn/23_Developers/bundles"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/bundles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bundle and explorer features

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/bundles)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to debug code by using the Databricks Connect integration in the Databricks extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/bundles](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/bundles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks IDE extension provides additional features within Visual Studio Code that enable you to define, deploy, and run [Declarative Automation Bundles](<bundles_ac2b9f.md>), and explore workspace files and Unity Catalog catalogs.

To install the Databricks IDE extension, see [Install the Databricks IDE extension](<install.md>).

## Declarative Automation Bundles support in projects

The Databricks IDE extension adds the following features for your Declarative Automation Bundles projects:

- Easy authentication and configuration of your Declarative Automation Bundles through the Visual Studio Code UI, including **AuthType** profile selection. See [Set up authorization for the Databricks IDE extension](<authentication.md>).
- A **Target** selector in the Databricks extension to quickly switch between bundle target environments. See [Change the target deployment workspace](<configure/_index.md>).
- The **Override Jobs cluster in bundle** option in the extension to enable easy cluster override.
- A **Bundles Resource Explorer** view, which allows you to browse your bundle resources using the Visual Studio Code UI, deploy your local Databricks Asset Bundle's resources to your remote Azure Databricks workspace with a single click, and go directly to your deployed resources in your workspace from Visual Studio Code. See [Bundle Resource Explorer](#resource-explorer).
- A **Bundles Variables View**, which enables you to browse and edit your bundle variables using the Visual Studio Code UI. See [Bundle Variables](#variables-view).

## Bundle Resource Explorer

The **Bundle Resource Explorer** view in the Databricks IDE extension uses the resource definitions in the bundle configuration of the project to display resources, including pipeline datasets and their schemas. It also allows you to deploy and run resources, validate and perform partial updates of pipelines, view pipeline run events and diagnostics, and navigate to resources in your remote Azure Databricks workspace. For information about bundle configuration resources, see [resources](<reference_7081ff/08_resources.md#resources>).

For example, given a simple job definition:

```yaml
resources:
  jobs:
    my-notebook-job:
      name: 'My Notebook Job'
      tasks:
        - task_key: notebook-task
          existing_cluster_id: 1234-567890-abcde123
          notebook_task:
            notebook_path: notebooks/my-notebook.py
```

The **Bundle Resource Explorer** view in the extension displays the notebook job resource:

![Bundle Resource Explorer](<../_media/bundle_resource_explorer_3e8582_c9fa21.png>)

### Deploy and run a job

To deploy the bundle, click the cloud (**Deploy bundle**) icon.

![Deploy bundle](<../_media/deploy_bundle_b13211_9b2e4b.png>)

To run the job, in the **Bundle Resource Explorer** view, select the name of the job, which is **My Notebook Job** in this example. Next click the play (**Deploy the bundle and run the resource**) icon.

![Deploy the bundle and run the resource](<../_media/deploy_run_resource_f6abc6_d0b80b.png>)

To view the running job, in the **Bundle Resource Explorer** view, expand the job name, click **Run Status**, and then click the link (**Open link externally**) icon.

![Open job link externally](<../_media/open_job_link_externally_f2f0f6_afe925.png>)

### Validate and diagnose pipeline problems

For a pipeline, you can trigger validation and a partial update by selecting the pipeline, then the check (**Deploy the bundle and validate the pipeline**) icon. The events of the run are displayed, and any failures can be diagnosed within the Visual Studio Code **PROBLEMS** panel.

![Deploy the bundle and validate the pipeline](<../_media/deploy_validate_pipeline_7a852f_d80105.png>)

![Pipeline run events](<../_media/pipeline_events_773d30_c18bab.png>)

## Bundle Variables

The **Bundle Variables View** view in the Databricks IDE extension displays any custom variables and associated settings that are defined in your bundle configuration. You can also define variables directly using the **Bundles Variables View**. These values override the ones set in the bundle configuration files. For information about custom variables, see [Custom variables](<variables/02_Custom_variables.md#custom-variables>).

For example, the **Bundle Variables View** view in the extension would display the following:

![Bundle Variables View](<../_media/bundle_variables_view_ebe3ff_a3eab5.png>)

For the variable `my_custom_var` defined in this bundle configuration:

```yaml
variables:
  my_custom_var:
    description: 'Max workers'
    default: '4'

resources:
  jobs:
    my_job:
      name: my_job

      tasks:
        - task_key: notebook_task
          job_cluster_key: job_cluster
          notebook_task:
            notebook_path: ../src/notebook.ipynb

      job_clusters:
        - job_cluster_key: job_cluster
          new_cluster:
            spark_version: 13.3.x-scala2.12
            node_type_id: i3.xlarge
            autoscale:
              min_workers: 1
              max_workers: ${var.my_custom_var}
```

## Workspace File System

The **Workspace File System** view of the Databricks IDE extension pane allows you to view and open your Databricks workspace files directly in Visual Studio Code or Cursor. Click a notebook to open it in Databricks. You can also create files or folders, or upload files to your workspace from the IDE using controls in the extension pane.

## Unity Catalog

The **Unity Catalog** view of the Databricks IDE extension pane displays your Databricks catalogs. Use the controls in this extension view to open a catalog, schema, or other data asset in Databricks.
