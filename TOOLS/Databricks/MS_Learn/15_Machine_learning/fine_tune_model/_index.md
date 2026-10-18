---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/fine_tune_model"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/fine-tune-model"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fine-tune Hugging Face models for a single GPU

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/fine-tune-model)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to fine-tune a natural language processing model with Hugging Face Transformers on a single node GPU.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/fine-tune-model](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/fine-tune-model); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to fine-tune a Hugging Face model with the Hugging Face `transformers` library on a single GPU. It also includes Databricks-specific recommendations for loading data from the lakehouse and logging models to MLflow, which enables you to use and govern your models on Azure Databricks.

The Hugging Face `transformers` library provides the [Trainer](https://huggingface.co/docs/transformers/main_classes/trainer) utility and [Auto Model](https://huggingface.co/docs/transformers/model_doc/auto) classes that enable loading and fine-tuning Transformers models.

These tools are available for the following tasks with simple modifications:

- Loading models to fine-tune.
- Constructing the configuration for the Hugging Face Transformers Trainer utility.
- Performing training on a single GPU.

See [What are Hugging Face Transformers?](<../huggingface.md>)

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Set up the training configuration](<02_Set_up_the_training_configuration.md>)
3. [Train and log to MLflow](<03_Train_and_log_to_MLflow.md>)
4. [Troubleshoot common CUDA errors](<04_Troubleshoot_common_CUDA_errors.md>)
