---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_recommender_system_lightning"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-recommender-system-lightning"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training of two tower recommendation model using Lightning

**Learn page, split into 7 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-recommender-system-lightning)

<!-- explainer:start -->
> **From Microsoft Learn** - Train a two-tower deep learning recommendation model on AI Runtime (serverless GPU) with PyTorch Lightning for distributed training.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-recommender-system-lightning](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-recommender-system-lightning); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-recommender-system-lightning.html)

Train a two tower recommendation model with the PyTorch Lightning `Trainer` API, distributed across 8 H100 GPUs on a single node of AI Runtime.

Reminders:

- For this demo, attach to **GPU 8xH100** to leverage distributed training across multiple GPUs.
- The `@distributed` decorator from the `serverless_gpu` Python library will distribute the PyTorch Lightning training function across 8 H100 GPUs.

To get started, configure your notebook to use serverless GPU:

1. Click the **Connect** dropdown at the top to open the compute selector.
2. Select **Serverless GPU**.
3. Open the **Environment** panel on the right side.
4. Select **8xH100** as your accelerator.
5. Select **AI v6** as your environment. Click **Apply**, then **Confirm**.

Your notebook is now connected to serverless GPU compute. The `@distributed` decorator will handle launching your training across all 8 GPUs.

Note

This example requires the Databricks AI environment version 6 or above.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [1) Install packages](<02_1_Install_packages.md>)
3. [2) Download and prepare dataset](<03_2_Download_and_prepare_dataset.md>)
4. [4) Two tower recommendation model definition](<04_4_Two_tower_recommendation_model_d.md>)
5. [5) Create the main training function](<05_5_Create_the_main_training_functio.md>)
6. [7) Test the best model checkpoint](<06_7_Test_the_best_model_checkpoint.md>)
7. [8) Register your model to MLflow for serving](<07_8_Register_your_model_to_MLflow_fo.md>)
