---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_ray_tune_cifar10"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-ray-tune-cifar10"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tune a CIFAR-10 model with Ray Tune

**Learn page, split into 6 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-ray-tune-cifar10)

<!-- explainer:start -->
> **From Microsoft Learn** - Tune a PyTorch image classifier on CIFAR-10 with Ray Tune, concurrent GPU trials, and early stopping.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-ray-tune-cifar10](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-ray-tune-cifar10); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-ray-tune-cifar10.html)

Use Ray Tune and the asynchronous successive halving algorithm (ASHA) to search for hyperparameters for a PyTorch image classifier on attached 1xA10 AI Runtime compute. This notebook shows how to:

- Start Ray on attached GPU compute.
- Define a checkpointed CIFAR-10 training function.
- Run four Ray Tune trials, with two fractional-GPU trials running concurrently.
- Select and evaluate the best trial.

Note

This example requires the Databricks AI environment version 6 or above.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Import libraries and configure the search](<02_Import_libraries_and_configure_the.md>)
3. [Prepare the dataset and model](<03_Prepare_the_dataset_and_model.md>)
4. [Define the Ray Tune training function](<04_Define_the_Ray_Tune_training_funct.md>)
5. [Run and monitor the search](<05_Run_and_monitor_the_search.md>)
6. [Evaluate the best checkpoint](<06_Evaluate_the_best_checkpoint.md>)
