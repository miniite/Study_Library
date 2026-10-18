---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/spark_pytorch_distributor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/distributed-training/spark-pytorch-distributor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training with TorchDistributor

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/distributed-training/spark-pytorch-distributor)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to perform distributed training on PyTorch machine learning models using the TorchDistributor. This article describes the development workflow when training from a notebook, and provides migration guidance if training is done using an external repository.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/distributed-training/spark-pytorch-distributor](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/distributed-training/spark-pytorch-distributor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to perform distributed training on PyTorch ML models using [TorchDistributor](https://github.com/apache/spark/blob/master/python/pyspark/ml/torch/distributor.py).

TorchDistributor is an open-source module in PySpark that helps users do distributed training with PyTorch on their Spark clusters, so it lets you launch PyTorch training jobs as Spark jobs. Under-the-hood, it initializes the environment and the communication channels between the workers and utilizes the CLI command `torch.distributed.run` to run distributed training across the worker nodes.

The [TorchDistributor API](https://spark.apache.org/docs/latest/api/python/reference/api/pyspark.ml.torch.distributor.TorchDistributor.html) supports the methods shown in the following table.

| Method and signature | Description |
| --- | --- |
| **`init(self, num_processes, local_mode, use_gpu)`** | Create an instance of TorchDistributor. |
| **`run(self, main, *args)`** | Runs distributed training by invoking `main(**kwargs)` if main is a function and runs the CLI command `torchrun main *args` if main is a file path. |

## Requirements

- Spark 3.4
- Databricks Runtime 13.0 ML or above

## Development workflow for notebooks

If the model creation and training process happens entirely from a notebook on your local machine or a [Databricks Notebook](<../20_Notebooks/notebooks.md>), you only have to make minor changes to get your code ready for distributed training.

1. **Prepare single node code:** Prepare and test the single node code with PyTorch, PyTorch Lightning, or other frameworks that are based on PyTorch/PyTorch Lightning like, the HuggingFace Trainer API.
2. **Prepare code for standard distributed training:** You need to [convert your single process training to distributed training](https://pytorch.org/tutorials/intermediate/ddp_tutorial.html). Have this distributed code all encompassed within one training function that you can use with the `TorchDistributor`.
3. **Move imports within training function:** Add the necessary imports, such as `import torch`, within the training function. Doing so allows you to avoid common pickling errors. Furthermore, the `device_id` that models and data are be tied to is determined by:

   ```python
   device_id = int(os.environ["LOCAL_RANK"])
   ```
4. **Launch distributed training:** Instantiate the `TorchDistributor` with the desired parameters and call `.run(*args)` to launch training.

The following is a training code example:

```python
from pyspark.ml.torch.distributor import TorchDistributor

def train(learning_rate, use_gpu):
  import torch
  import torch.distributed as dist
  import torch.nn.parallel.DistributedDataParallel as DDP
  from torch.utils.data import DistributedSampler, DataLoader

  backend = "nccl" if use_gpu else "gloo"
  dist.init_process_group(backend)
  device = int(os.environ["LOCAL_RANK"]) if use_gpu  else "cpu"
  model = DDP(createModel(), **kwargs)
  sampler = DistributedSampler(dataset)
  loader = DataLoader(dataset, sampler=sampler)

  output = train(model, loader, learning_rate)
  dist.cleanup()
  return output

distributor = TorchDistributor(num_processes=2, local_mode=False, use_gpu=True)
distributor.run(train, 1e-3, True)
```

## Migrate training from external repositories

If you have an existing distributed training procedure stored in an external repository, you can easily migrate to Azure Databricks by doing the following:

1. **Import the repository:** Import the external repository as a [Databricks Git folder](<../23_Developers/repos.md>).
2. **Create a new notebook** Initialize a new Azure Databricks Notebook within the repository.
3. **Launch distributed training** In a notebook cell, call `TorchDistributor` like the following:

```python
from pyspark.ml.torch.distributor import TorchDistributor

train_file = "/path/to/train.py"
args = ["--learning_rate=0.001", "--batch_size=16"]
distributor = TorchDistributor(num_processes=2, local_mode=False, use_gpu=True)
distributor.run(train_file, *args)
```

## Troubleshooting

A common error for the notebook workflow is that objects cannot be found or pickled when running distributed training. This can happen when the library import statements are not distributed to other executors.

To avoid this issue, include all import statements (for example, `import torch`) *both* at the top of the training function that is called with `TorchDistributor(...).run(<func>)` and inside any other user-defined functions called in the training method.

### NCCL failure: `ncclInternalError: Internal check failed.`

When you encounter this error during multi-node training, it typically indicates a problem with network communication among GPUs. This issue arises when NCCL (NVIDIA Collective Communications Library) cannot use certain network interfaces for GPU communication.

To resolve this error, add the following snippet in your training code to use the primary network interface.

```python
import os
os.environ["NCCL_SOCKET_IFNAME"] = "eth0"
```

### Gloo failure: `RuntimeError: Connection refused`

You may potentially run into this error when using Gloo for distributed training on CPU instances. To resolve this error, add the following snippet in your training code:

```python
import os
os.environ["GLOO_SOCKET_IFNAME"] = "eth0"
```

## Example notebooks

The following notebook examples demonstrate how to perform distributed training with PyTorch.

#### End-to-end distributed training on Databricks notebook

[Get notebook](https://docs.databricks.com/notebooks/source/deep-learning/torch-distributor-notebook.html)

#### Distributed fine-tuning a Hugging Face model notebook

[Get notebook](https://docs.databricks.com/notebooks/source/deep-learning/distributed-fine-tuning-hugging-face.html)

#### Distributed training on a PyTorch File notebook

[Get notebook](https://docs.databricks.com/notebooks/source/deep-learning/torch-distributor-file.html)

#### Distributed training using PyTorch Lightning notebook

[Get notebook](https://docs.databricks.com/notebooks/source/deep-learning/torch-distributor-lightning.html)
