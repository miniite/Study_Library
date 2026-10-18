---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/quickstart_e8e0d4"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/quickstart"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Runtime Notebook quickstart

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/quickstart)

<!-- explainer:start -->
> **From Microsoft Learn** - Run your first workload on AI Runtime serverless GPU compute in minutes: attach a notebook to a GPU and run a short PyTorch training step.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/quickstart](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/quickstart); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Use AI Runtime to go from an empty notebook to PyTorch on a GPU in a few clicks. Attach a notebook to **Serverless GPU** with no cluster to set up, and get GPU monitoring, a terminal on the GPU node, and Genie Code built in.

![An AI Runtime notebook attached to Serverless GPU, with callouts for selecting the GPU type, configuring the environment, monitoring utilization, using the agent to code, and opening a terminal.](<../_media/air_notebook_overview_f9e471_da2a9d.png>)

## Requirements

Your workspace must have AI Runtime enabled and be in a supported region. See  [Requirements](<overview.md#requirements>).

## Step 1: Attach a notebook to a GPU

1. Create or open a notebook.
2. From the compute drop-down at the top of the notebook, select **Serverless GPU**.
3. In the **Accelerator** field, select **1xA10**.
4. Click **Apply**, and then **Confirm**.

Tip

Start with **1xA10** for development and small workloads. Move to **1xH100** or **8xH100** when you need more GPU memory or multi-GPU distributed training. See  [Hardware options](<overview.md#hardware-options>).

## Step 2: Run your first GPU code

The default **Databricks AI environment** comes with PyTorch, Transformers, vLLM, pandas, and many more packages preinstalled. For the full list, see the [Databricks AI environment](<environment/_index.md>).

Run the following notebook to confirm the GPU is attached and run one training step:

#### AI Runtime quickstart notebook

[Get notebook](https://docs.databricks.com/notebooks/source/getting-started/ai-runtime-quickstart.html)

You are now training on serverless GPU compute.

## Explore the GPU notebook

The notebook comes with tooling to help you work on the GPU. You can switch base environments, monitor GPU utilization, open a terminal on the GPU node, and use Genie Code to write and debug your code.

### Switch environments

Click **Environment** in the right panel to pick a different base environment or accelerator. See [Set up your environment](<environment/_index.md>).

![The Environment side panel with the Base environment drop-down open, showing Standard and AI environment versions.](<../_media/air_notebook_env_413fa7_f0f11a.png>)

### Watch GPU utilization

Click **GPU resources** in the right panel to see live GPU utilization and memory while your code runs. See [Monitor live GPU resources](<tracking_observability/_index.md>).

![The GPU resources pane showing GPU utilization and memory usage charts over time.](<../_media/air_notebook_resource_e6dc91_fb4b2c.png>)

### Open a terminal on the GPU node

Click **Terminal** at the bottom right to get a shell on the GPU node. Run `nvidia-smi`, inspect files, or debug processes directly. See [Run shell commands in Azure Databricks web terminal](<../18_Compute/web_terminal.md>).

![A web terminal running nvidia-smi on an H100 GPU node.](<../_media/air_notebook_terminal_858a53_6cc6fe.png>)

### Let Genie Code write and debug for you

Click **Genie Code** in the right panel and describe what you want. The agent can write training code, fix dependency conflicts, and debug GPU failures. See [Use Genie Code with AI Runtime](<../11_Genie/genie_code_d60cf5.md>).

![The Genie Code pane with a prompt asking the agent to fix a torchao library conflict.](<../_media/air_notebook_genie_b2b668_b04189.png>)

## Next steps

- Clone an end-to-end notebook from [AI Runtime examples](<examples.md>).
- Scale across multiple GPUs with [Distributed training in notebooks](<distributed_training/_index.md>).
