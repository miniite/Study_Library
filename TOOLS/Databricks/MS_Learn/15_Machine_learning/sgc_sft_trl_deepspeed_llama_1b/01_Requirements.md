---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_sft_trl_deepspeed_llama_1b/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fine-tune Llama 3.2 1B using AI Runtime - Requirements

[← overview](<_index.md>) · [Configure Unity Catalog and environment variables →](<02_Configure_Unity_Catalog_and_enviro.md>) · section 1/8 of [Fine-tune Llama 3.2 1B using AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Fully fine-tune Llama 3.2 1B with supervised fine-tuning and DeepSpeed ZeRO Stage 3 on 8 H100 GPUs on AI Runtime (serverless GPU).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This notebook requires the following:

- **AI Runtime**: The notebook uses Databricks AI Runtime with 8 H100 GPUs for distributed training. No cluster configuration is needed.
- **Unity Catalog**: A Unity Catalog catalog and schema to store model checkpoints and register the trained model.
- **HuggingFace token**: A HuggingFace access token stored in Databricks secrets to download the base model and dataset.
- **Python packages**: AI Runtime preinstalls most required libraries. The setup section below installs `deepspeed`.

## Connect to serverless GPU compute

This notebook requires serverless GPU compute. To connect:

1. Click the notebook's compute selector in the top right and select **Serverless GPU**.
2. On the right side, click the environment button.
3. Select **8xH100** as the **Accelerator**.
4. Choose **AI v6** environment from the right panel that contains all the required libraries to run this notebook example.
5. Click **Apply**.

The training function automatically provisions 8 H100 GPUs for distributed training.

## Install required packages

AI Runtime already has most of the required libraries preinstalled. For this example, you need to install only `deepspeed`.

```python
%pip install deepspeed==0.19.1
%restart_python
```
