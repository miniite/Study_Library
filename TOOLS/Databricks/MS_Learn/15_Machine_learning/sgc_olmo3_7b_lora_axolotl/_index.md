---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_olmo3_7b_lora_axolotl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-olmo3-7b-lora-axolotl"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fine-tune Olmo3 7B with Axolotl on multi-GPU serverless compute

**Learn page, split into 4 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-olmo3-7b-lora-axolotl)

<!-- explainer:start -->
> **From Microsoft Learn** - Fine-tune an Olmo3 7B model with LoRA and the Axolotl framework on AI Runtime (serverless GPU) using distributed training.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-olmo3-7b-lora-axolotl](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-olmo3-7b-lora-axolotl); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-olmo3-7b-lora-axolotl.html)

Fine-tune the [Olmo3 7B Instruct model](https://huggingface.co/allenai/Olmo-3-7B-Instruct-SFT) on AI Runtime using [Axolotl](https://github.com/axolotl-ai-cloud/axolotl). Axolotl provides a high-performance framework for LLM post-training with QLoRA (Quantized Low-Rank Adaptation), enabling efficient fine-tuning on multi-GPU infrastructure. The trained model is logged to MLflow and registered in Unity Catalog for deployment.

Note

This example requires the Databricks AI environment version 5 or above.

## Sections (read in order)

1. [Connect to serverless GPU compute](<01_Connect_to_serverless_GPU_compute.md>)
2. [Configure training parameters](<02_Configure_training_parameters.md>)
3. [Run distributed training on serverless GPU compute](<03_Run_distributed_training_on_server.md>)
4. [Register the fine-tuned model to Unity Catalog](<04_Register_the_fine_tuned_model_to_U.md>)
