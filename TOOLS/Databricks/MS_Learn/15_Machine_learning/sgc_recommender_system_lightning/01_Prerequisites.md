---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_recommender_system_lightning/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-recommender-system-lightning"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training of two tower recommendation model using Lightning - Prerequisites

[← overview](<_index.md>) · [1) Install packages →](<02_1_Install_packages.md>) · section 1/7 of [Distributed training of two tower recommendation model using Lightning](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Train a two-tower deep learning recommendation model on AI Runtime (serverless GPU) with PyTorch Lightning for distributed training.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-recommender-system-lightning](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-recommender-system-lightning); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before running through this demo, configure the widget variables at the top of this notebook:

- `uc_catalog`: The Unity Catalog catalog where the trained model is registered.
- `uc_schema`: The Unity Catalog schema from the above catalog where the trained model is registered.

The dataset is downloaded automatically during the notebook run. The model is saved in `<uc_catalog>.<uc_schema>.<model_name_in_registry>`.

## Two tower recommendation model

For more insight into the two tower recommendation model, view the following resources:

- [Hopsworks definition](https://www.hopsworks.ai/dictionary/two-tower-embedding-model)
- [TorchRec's training implementation](https://github.com/pytorch/torchrec/blob/main/examples/retrieval/two_tower_train.py#L75)

### Instructions:

Below, the code walks you through how to:

1. Install packages
2. Download and prepare dataset
3. Required training configurations
4. Two tower recommendation model definition
5. Creating the main training function
6. Training the two tower model
7. Perform inference
8. Register your model to MLflow for serving
