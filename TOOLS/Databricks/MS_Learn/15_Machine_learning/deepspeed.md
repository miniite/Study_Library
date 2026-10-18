---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/deepspeed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/distributed-training/deepspeed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training with DeepSpeed distributor

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/distributed-training/deepspeed)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to perform distributed training on PyTorch machine learning models using the DeepSpeed distributor.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/distributed-training/deepspeed](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/distributed-training/deepspeed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to perform distributed training on PyTorch ML models using the [DeepSpeed distributor](https://github.com/deepspeedai/DeepSpeed).

The DeepSpeed distributor is built on top of [TorchDistributor](<spark_pytorch_distributor.md>) and is a recommended solution for customers with models that require higher compute power, but are limited by memory constraints.

The [DeepSpeed](https://deepspeed.readthedocs.io/en/latest/training.html) library is an open-source library developed by Microsoft and is available in Databricks Runtime 14.0 ML or above. It offers optimized memory usage, reduced communication overhead, and advanced pipeline parallelism that allow for scaling of models and training procedures that would otherwise be unattainable on standard hardware.

The following are example scenarios where the DeepSpeed distributor is beneficial:

- Low GPU memory.
- Large model training.
- Large input data, like during batch inference.

## Example notebook for distributed training with DeepSpeed

The following notebook example demonstrates how to perform distributed training with DeepSpeed distributor.

#### Fine-tune Llama 2 7B Chat with DeepspeedTorchDistributor notebook

[Get notebook](https://docs.databricks.com/notebooks/source/deep-learning/fine-tune-llama2-deepspeed.html)
