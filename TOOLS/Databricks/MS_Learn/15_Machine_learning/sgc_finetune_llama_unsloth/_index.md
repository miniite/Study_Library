---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_finetune_llama_unsloth"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Finetune Llama-3.2-3B with Unsloth

**Learn page, split into 5 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth)

<!-- explainer:start -->
> **From Microsoft Learn** - Fine-tune Llama-3.2-3B with the Unsloth library and LoRA for parameter-efficient training on a single GPU on AI Runtime (serverless GPU).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-finetune-llama-unsloth.html)

Finetune the Llama-3.2-3B large language model using the [Unsloth](https://github.com/unslothai/unsloth) library. Unsloth provides optimized implementations for parameter-efficient fine-tuning (PEFT) techniques like LoRA (Low-Rank Adaptation), enabling faster training with reduced memory usage.

The notebook covers:

- Loading and configuring the base Llama-3.2-3B model
- Creating a PEFT model with LoRA adapters
- Processing training data from the FineTome-100k dataset
- Training with supervised fine-tuning (SFT)
- Logging experiments with MLflow
- Registering the fine-tuned model in Unity Catalog

Note

This example requires the Databricks AI environment version 6 or above.

## Sections (read in order)

1. [Requirements: Serverless GPU compute + Configure Unity Catalog and model settings](<01_Requirements_Serverless_GPU_comput.md>)
2. [Apply LoRA adapters for efficient fine-tuning](<02_Apply_LoRA_adapters_for_efficient.md>)
3. [Load and format the training dataset](<03_Load_and_format_the_training_datas.md>)
4. [Configure the supervised fine-tuning trainer](<04_Configure_the_supervised_fine_tuni.md>)
5. [Merge LoRA adapters and register in Unity Catalog](<05_Merge_LoRA_adapters_and_register_i.md>)
