---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_distributed_pytorch_fsdp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-pytorch-fsdp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training using PyTorch FSDP on serverless GPU compute

**Learn page, split into 5 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-pytorch-fsdp)

<!-- explainer:start -->
> **From Microsoft Learn** - Train Transformer models using PyTorch FSDP distributed training on AI Runtime (serverless GPU) to shard model parameters across multiple GPUs efficiently.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-pytorch-fsdp](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-pytorch-fsdp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-distributed-pytorch-fsdp.html)

Train a Transformer model with distributed training using PyTorch's Fully Sharded Data Parallel (FSDP) on AI Runtime. FSDP is a data parallelism technique that shards model parameters, gradients, and optimizer states across multiple GPUs, enabling efficient training of large models that don't fit on a single GPU.

In this example, you'll learn how to:

- Set up distributed training with the [serverless GPU distributed training API](<../spark_pytorch_distributor.md>)
- Define and train a 10M parameter Transformer model using FSDP
- Save distributed checkpoints during training
- Track experiments with MLflow
- Load checkpoints for inference or continued training

This notebook uses synthetic data to keep it self-contained, but you can adapt it to work with your own datasets.

**Key concepts:**

- **FSDP (Fully Sharded Data Parallel)**: A PyTorch distributed training strategy that shards model parameters across GPUs to reduce memory usage and enable training of larger models.
- **Serverless GPU compute**: Databricks managed GPU compute that automatically scales and provisions resources for your workloads.

For more information, see [Multi-GPU and multi-node distributed training](<../gpu_distributed_training.md>).

Note

This example requires the Databricks AI environment version 5 or above.

## Sections (read in order)

1. [Connect to serverless GPU compute + Configure Unity Catalog locations](<01_Connect_to_serverless_GPU_compute.md>)
2. [Define helper functions and synthetic dataset](<02_Define_helper_functions_and_synthe.md>)
3. [Define the Transformer model with FSDP](<03_Define_the_Transformer_model_with.md>)
4. [Define the distributed training function](<04_Define_the_distributed_training_fu.md>)
5. [Load a model checkpoint](<05_Load_a_model_checkpoint.md>)
