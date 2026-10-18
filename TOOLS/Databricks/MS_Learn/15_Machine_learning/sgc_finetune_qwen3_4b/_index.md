---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_finetune_qwen3_4b"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3-4b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Full fine-tuning of Qwen3-4B

**Learn page, split into 5 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3-4b)

<!-- explainer:start -->
> **From Microsoft Learn** - Full-weight fine-tune the Qwen3-4B large language model on a single H100 GPU with AI Runtime (serverless GPU) for maximum model customization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3-4b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3-4b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-finetune-qwen3-4b.html)

Fully fine-tune the Qwen3-4B large language model on a single H100 GPU. This walkthrough shows how to:

- Run **full fine-tuning**, which updates every model parameter for maximum adaptation to your data
- Use the **Databricks AI v6 environment** without installing any additional libraries
- Leverage **TRL (Transformer Reinforcement Learning)** for supervised fine-tuning
- Register the fine-tuned model in Unity Catalog for governance and deployment

**Key concepts:**

- **Full fine-tuning**: Updates all model weights, giving the model the greatest capacity to learn from your dataset at the cost of higher memory and compute than parameter-efficient methods
- [TRL](https://huggingface.co/docs/trl): A library for training language models with reinforcement learning and supervised fine-tuning
- **Memory-efficient training**: Uses BF16 mixed precision and gradient checkpointing to fit a 4B-parameter full fine-tune on a single H100 GPU

Note

This example requires the Databricks AI environment version 6 or above.

## Sections (read in order)

1. [Full fine-tuning vs LoRA decision matrix](<01_Full_fine_tuning_vs_LoRA_decision.md>)
2. [Configuration setup](<02_Configuration_setup.md>)
3. [Initialize model and tokenizer](<03_Initialize_model_and_tokenizer.md>)
4. [Train the model](<04_Train_the_model.md>)
5. [Register model in Unity Catalog](<05_Register_model_in_Unity_Catalog.md>)
