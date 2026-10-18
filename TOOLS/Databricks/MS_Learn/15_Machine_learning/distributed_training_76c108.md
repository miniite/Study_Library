---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/distributed_training_76c108"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/distributed-training/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/distributed-training/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to perform distributed training of machine learning models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/distributed-training/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/distributed-training/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When possible, Azure Databricks recommends that you train neural networks on a single machine; distributed code for training and inference is more complex than single-machine code and slower due to communication overhead. However, you should consider distributed training and inference if your model or your data are too large to fit in memory on a single machine. For these workloads, Databricks Runtime ML includes the TorchDistributor, DeepSpeed distributor and Ray packages.

Azure Databricks also offers distributed training for Spark ML models with the `pyspark.ml.connect` module.

Note

Databricks does not recommend running *multi-node* distributed training using [NC-series VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/nc-series) due to low inter-node network performance. Instead, use one multi-GPU node, or use a different GPU VM size such as the [NCasT4\_v3-series](https://learn.microsoft.com/en-us/azure/virtual-machines/nct4-v3-series), which supports accelerated networking.

## DeepSpeed distributor

The DeepSpeed distributor is built on top of [TorchDistributor](<spark_pytorch_distributor.md>) and is a recommended solution for customers with models that require higher compute power, but are limited by memory constraints. DeepSpeed is an open-source library developed by Microsoft and offers optimized memory usage, reduced communication overhead, and advanced pipeline parallelism. Learn more about [Distributed training with DeepSpeed distributor](<deepspeed.md>)

## TorchDistributor

[TorchDistributor](https://spark.apache.org/docs/latest/api/python/reference/api/pyspark.ml.torch.distributor.TorchDistributor.html) is an open-source module in PySpark that helps users do distributed training with PyTorch on their Spark clusters, so it lets you launch PyTorch training jobs as Spark jobs. Under-the-hood, it initializes the environment and the communication channels between the workers and utilizes the CLI command `torch.distributed.run` to run distributed training across the worker nodes. Learn more about [Distributed training with TorchDistributor](<spark_pytorch_distributor.md>).

## Ray

[Ray](https://docs.ray.io/en/latest/ray-overview/index.html) is an open-source framework that specializes in parallel compute processing for scaling ML workflows and AI applications. See [What is Ray on Azure Databricks?](<ray_66f134.md>).

## Spark ML

Use the `pyspark.ml.connect` module to perform distributed training to train Spark ML models and run model inference. In Databricks Runtime 17.0 and above, Spark ML is enabled by default in Standard compute resources, allowing you to use Spark’s distributed machine learning capabilities without managing a full cluster. See [Train Spark ML models on Databricks Connect with `pyspark.ml.connect`](<distributed_ml_for_spark_connect.md>).
