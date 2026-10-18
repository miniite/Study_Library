---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/create_fine_tune_run/01_Requirements_Create_a_training_run"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/create-fine-tune-run"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a training run using the Foundation Model Fine-tuning API (EoL) - Requirements + Create a training run

[← overview](<_index.md>) · [Configure a training run →](<02_Configure_a_training_run.md>) · section 1/2 of [Create a training run using the Foundation Model Fine-tuning API (EoL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - This article explains how to use the Foundation Model Fine-tuning (now part of Databricks Model Training) API to create, configure, and manage training runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/create-fine-tune-run](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/create-fine-tune-run); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

See [Requirements](<../foundation_model_training.md#required>).

To create training runs programmatically, use the `create()` function. This function trains a model on the provided dataset and saves the trained model for inference.

The required inputs are the model you want to train, the location of your training dataset, and where to register your model. There are also optional parameters that allow you to perform evaluation and change the hyperparameters of your run.

After the run completes, the completed run and final checkpoint are saved, the model is cloned, and that clone is registered to Unity Catalog as a model version for inference.

The model from the completed run, **not** the cloned model version in Unity Catalog, is saved to MLflow. The checkpoints can be used for continued fine-tuning tasks.

See [Configure a training run](#configure) for details about arguments for the `create()` function.

```python
from databricks.model_training import foundation_model as fm

run = fm.create(
  model='meta-llama/Llama-3.2-3B-Instruct',
  train_data_path='dbfs:/Volumes/main/mydirectory/ift/train.jsonl', # UC Volume with JSONL formatted data
  # Public HF dataset is also supported
  # train_data_path='mosaicml/dolly_hhrlhf/train'
  register_to='main.mydirectory', # UC catalog and schema to register the model to
)
```
