---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/connecting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/connecting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to AI Runtime from a notebook

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/connecting)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect a notebook to AI Runtime serverless GPU compute for interactive training, then schedule it as a recurring job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/connecting](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/connecting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Attaching a notebook to AI Runtime is the primary way to run training and fine-tuning workloads. You develop interactively against a GPU, then schedule the same notebook as a recurring job when it is ready for production.

Key points on this page:

- Attach a notebook to **Serverless GPU** to develop interactively on a GPU, with no cluster setup.
- Schedule the same notebook as a recurring job from the notebook UI, the Jobs API, or Declarative Automation Bundles.
- For multi-GPU training from a notebook, see [Distributed training in notebooks](<distributed_training/_index.md>).

This page covers notebooks. To reach AI Runtime another way, see [connect from an IDE over an SSH tunnel](<ssh_tunnel/_index.md>), submit jobs from your laptop with the [Use the Databricks CLI with AI Runtime](<cli.md>), or run [Ray](<ray/_index.md>). To productionize training code (not a notebook) with Declarative Automation Bundles, see [Schedule GPU workloads and compose tasks](<productionizing_training_workloads/_index.md>).

## Connect to a notebook

This is the primary way to use AI Runtime. To connect your notebook and configure the environment:

1. From a notebook, click the compute drop-down menu at the top and select **Serverless GPU**.

   ![The notebook compute drop-down menu with Serverless GPU selected as the compute for an AI Runtime notebook.](<../_media/notebook_select_serverless_gpu_179b22_302843.gif>)
2. Click the ![Environment icon.](<../_media/slidersicon_6a6c6b_48efa1.svg>) to open the **Environment** side panel.
3. Select an accelerator from the **Accelerator** field. For distributed training workloads, select **8xH100**. See  [Hardware options](<overview.md#hardware-options>) for guidance on choosing an accelerator.
4. Select **Standard v6** for the [Standard environment](<environment/_index.md>), or **AI v6** for the [AI environment](<environment/_index.md>), from the **Base environment** field.
5. Click **Apply** and then **Confirm** that you want to apply the AI Runtime to your notebook environment.

   ![The Environment side panel showing the Accelerator and Base environment fields for an AI Runtime notebook.](<../_media/notebook_environment_panel_accelerator_6_88ce54.gif>)

Note

Connection to your compute auto-terminates after 60 minutes of inactivity.

Tip

For operations that do not require GPUs (for example, cloning a Git repository, converting data formats, or exploratory data analysis), attach your notebook to a CPU cluster to preserve GPU resources.

## Schedule a notebook

You can schedule notebooks that use AI Runtime as recurring jobs, either from the notebook UI or programmatically. See [Create and manage scheduled notebook jobs](<../20_Notebooks/schedule_notebook_jobs.md>) for more details.

To schedule from the notebook you want to run:

1. Select the **Schedule** button on the top right.
2. Select **Add schedule**.
3. Populate the **New schedule** form with the *Job name*, *Schedule*, and *Compute*.
4. Select **Create**.



Note

Adding dependencies using the **Environments** panel is not supported for AI Runtime scheduled jobs. Dependencies must be installed programmatically within your notebook (for example, `%pip install`). Auto-recovery is not supported. If your job fails due to incompatible packages, you must manually fix and re-run.

For workloads that may exceed the 7-day maximum runtime, implement manual checkpointing to allow resumption. We recommend using Unity Catalog volumes via `UCVolumeWriter` and `UCVolumeReader` from `databricks.air.data`. See [Checkpoint with Distributed Checkpoint (DCP)](<performance_and_resiliency/_index.md>).

### Schedule with the Jobs and pipelines UI

You can also create and schedule jobs from the **Jobs and pipelines** UI. See [Create a new job](<../07_Data_Engineering/configure_job/_index.md>) for step-by-step guidance.



Important

Running a scheduled notebook job that uses a workspace base environment, including the [Databricks AI environment](<environment/_index.md>), is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). A workspace admin must turn on the **Serverless workspace base environment support in Jobs** preview. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

### Schedule with the Jobs API and Declarative Automation Bundles

You can programmatically create and manage AI Runtime notebook jobs using the [Databricks Jobs API](https://docs.databricks.com/api/workspace/jobs) or [Declarative Automation Bundles](<../23_Developers/bundles_ac2b9f.md>). Configure the compute type as serverless GPU in your job or bundle definition to automate deployment pipelines.

To run your own training command against a directory of code instead of a notebook, and to build multi-task jobs and scheduled pipelines, see [Schedule GPU workloads and compose tasks](<productionizing_training_workloads/_index.md>).

The following example shows a Declarative Automation Bundles configuration for a scheduled AI Runtime notebook job using the [Standard environment](<environment/_index.md>):

```yaml
resources:
  jobs:
    sample_job:
      name: sample_job_h100

      trigger:
        periodic:
          interval: 1
          unit: DAYS

      parameters:
        - name: catalog
          default: ${var.catalog}
        - name: schema
          default: ${var.schema}

      environments:
        - environment_key: default
          spec:
            environment_version: '6'

      tasks:
        - task_key: notebook_task
          notebook_task:
            notebook_path: /Workspace/Users/your_email/your_notebook
          environment_key: default
          compute:
            hardware_accelerator: GPU_8xH100
```

To use the [Databricks AI environment](<environment/_index.md>) instead of the Standard environment, set `base_environment` to the AI environment identifier (for example, `databricks_ai_v6` for AI v6) in the environment `spec` and reference it from the task's `environment_key`:

Important

Selecting a Databricks AI environment as a workspace base environment in a job is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). A workspace admin must turn on the **Serverless workspace base environment support in Jobs** preview. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

```yaml
resources:
  jobs:
    sample_job:
      name: sample_job_aiv6_h100

      trigger:
        periodic:
          interval: 1
          unit: DAYS

      parameters:
        - name: catalog
          default: ${var.catalog}
        - name: schema
          default: ${var.schema}

      environments:
        - environment_key: aiv6
          spec:
            base_environment: databricks_ai_v6

      tasks:
        - task_key: notebook_task
          notebook_task:
            notebook_path: /Workspace/Users/your_email/your_notebook
          environment_key: aiv6
          compute:
            hardware_accelerator: GPU_8xH100
```
