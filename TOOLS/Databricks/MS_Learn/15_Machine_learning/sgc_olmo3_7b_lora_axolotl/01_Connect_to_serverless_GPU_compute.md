---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_olmo3_7b_lora_axolotl/01_Connect_to_serverless_GPU_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-olmo3-7b-lora-axolotl"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fine-tune Olmo3 7B with Axolotl on multi-GPU serverless compute - Connect to serverless GPU compute

[← overview](<_index.md>) · [Configure training parameters →](<02_Configure_training_parameters.md>) · section 1/4 of [Fine-tune Olmo3 7B with Axolotl on multi-GPU serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Fine-tune an Olmo3 7B model with LoRA and the Axolotl framework on AI Runtime (serverless GPU) using distributed training.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-olmo3-7b-lora-axolotl](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-olmo3-7b-lora-axolotl); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This notebook requires serverless GPU compute. To connect:

1. Click the notebook's compute selector in the top right and select **Serverless GPU**
2. On the right side, click the environment button
3. Select **8xH100** as the **Accelerator**
4. Select **AI v5** as your environment, then click **Apply**

## Install required dependencies

Installs Axolotl with Flash Attention support and compatible versions of trl and optimization libraries. The `cut-cross-entropy` package provides memory-efficient loss computation for large language models.

```python
%pip install --no-build-isolation "axolotl[flash-attn]==0.13.1"
%pip install "trl==0.27.1"
%pip install "torchao==0.16.0"
%pip install "cut-cross-entropy[transformers] @ git+https://github.com/axolotl-ai-cloud/ml-cross-entropy.git@f4b5712"
dbutils.library.restartPython()
```

## Retrieve HuggingFace token

Retrieves the HuggingFace authentication token from Databricks secrets. This token is required to download the Olmo3 7B base model from the HuggingFace Hub.

```python
HF_TOKEN = dbutils.secrets.get(scope="sgc-nightly-notebook", key="hf_token")
```
