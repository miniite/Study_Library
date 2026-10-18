---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/deep_learning"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/deep-learning"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deep learning

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/deep-learning)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about training deep learning models in Azure Databricks using PyTorch, Tensorflow, TorchDistributor,and DeepSpeed.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/deep-learning](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/deep-learning); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article gives a brief introduction to using PyTorch, Tensorflow, and distributed training for developing and fine-tuning deep learning models on Azure Databricks. It also includes links to pages with example notebooks illustrating how to use those tools.

- For general guidelines on optimizing deep learning workflows on Azure Databricks, see [Best practices for deep learning on Azure Databricks](<dl_best_practices/_index.md>).
- For information about working with large language models and AI on Azure Databricks, see:
  - [Develop agents on Azure Databricks](<../13_Develop_agents/agents.md>).
  - [Machine learning on Azure Databricks](<machine_learning.md>).

- For information and guidance on using serverless GPU with AI Runtime for single and multi-node deep learning workloads, see [AI Runtime](<ai_runtime.md>).

## PyTorch

PyTorch is included in Databricks Runtime ML and provides GPU accelerated tensor computation and high-level functionalities for building deep learning networks. You can perform single node training or distributed training with PyTorch on Databricks. See [PyTorch](<pytorch.md>). For an end-to-end tutorial notebook using PyTorch and MLflow, see [MLflow 3 deep learning workflow](<../04_Get_started_tutorials/mlflow3_dl_workflow.md>).

## TensorFlow

Databricks Runtime ML includes TensorFlow and TensorBoard, so you can use these libraries without installing any packages. TensorFlow supports deep-learning and general numerical computations on CPUs, GPUs, and clusters of GPUs. TensorBoard provides visualization tools to help you debug and optimize machine learning and deep learning workflows. See [TensorFlow](<tensorflow.md>) for single node and distributed training examples.

## Distributed training

Because deep learning models are data and computation-intensive, distributed training can be important. For examples of distributed deep learning using integrations with Ray, TorchDistributor, and DeepSpeed see [Distributed training](<distributed_training_76c108.md>).

## Track deep learning model development

Tracking remains a cornerstone of the MLflow ecosystem and is especially vital for the iterative nature of deep learning. Databricks uses MLflow to track deep learning training runs and model development. See [Track model development using MLflow](<tracking/_index.md>).
