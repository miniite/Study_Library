---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_api_h100_starter"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-api-h100-starter"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started: Serverless GPU compute with H100 GPUs

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-api-h100-starter)

<!-- explainer:start -->
> **From Microsoft Learn** - Run distributed GPU workloads on AI Runtime (serverless GPU) with H100 accelerators using the serverless\_gpu Python library.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-api-h100-starter](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-api-h100-starter); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-api-h100-starter.html)

Connect to H100 GPUs and run distributed workloads on AI Runtime using the `serverless_gpu` Python library.

The `serverless_gpu` library enables seamless execution of GPU workloads directly from Databricks notebooks. It provides decorators and runtime utilities for distributed GPU computing. To learn more, see the [Serverless GPU API documentation](https://api-docs.databricks.com/python/serverless_gpu/index.html).

Note

This example requires the Databricks AI environment version 6 or above.

## Connect to serverless GPU compute

To run this notebook, you need access to Databricks Serverless GPU compute with H100 accelerators.

1. From the compute selector, select **Serverless GPU**.
2. In the "Environment" tab on the right side, select **8xH100** for your accelerator. This option uses 8 H100 chips on a single node.
3. Choose **AI v6** environment from the right panel that contains all the required libraries to run this notebook example.
4. Click **Apply**.

## When to use H100 GPUs

Compared to A10s, H100s offer larger floating-point operations per second (FLOPS) and high-bandwidth memory (HBM). Use H100s for large model **training** where high throughput and/or large GPU memory is needed.

## Verify GPU connection

Use the `nvidia-smi` command to confirm that you're connected to 8 H100 GPUs. This command displays GPU information including model, memory, and utilization.

```python
%sh nvidia-smi
```

```output
Thu Jan 15 17:56:54 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 575.57.08              Driver Version: 575.57.08      CUDA Version: 12.9     |
|-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA H100 80GB HBM3          On  |   00000000:53:00.0 Off |                    0 |
| N/A   26C    P0             70W /  700W |       0MiB /  81559MiB |      0%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+
|   1  NVIDIA H100 80GB HBM3          On  |   00000000:64:00.0 Off |                    0 |
| N/A   28C    P0             68W /  700W |       0MiB /  81559MiB |      0%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+
|   2  NVIDIA H100 80GB HBM3          On  |   00000000:75:00.0 Off |                    0 |
| N/A   26C    P0             71W /  700W |       0MiB /  81559MiB |      0%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+
|   3  NVIDIA H100 80GB HBM3          On  |   00000000:86:00.0 Off |                    0 |
| N/A   29C    P0             68W /  700W |       0MiB /  81559MiB |      0%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+
|   4  NVIDIA H100 80GB HBM3          On  |   00000000:97:00.0 Off |                    0 |
| N/A   27C    P0             67W /  700W |       0MiB /  81559MiB |      0%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+
|   5  NVIDIA H100 80GB HBM3          On  |   00000000:A8:00.0 Off |                    0 |
| N/A   26C    P0             67W /  700W |       0MiB /  81559MiB |      0%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+
|   6  NVIDIA H100 80GB HBM3          On  |   00000000:B9:00.0 Off |                    0 |
| N/A   26C    P0             69W /  700W |       0MiB /  81559MiB |      0%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+
|   7  NVIDIA H100 80GB HBM3          On  |   00000000:CA:00.0 Off |                    0 |
| N/A   26C    P0             67W /  700W |       0MiB /  81559MiB |      0%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|  No running processes found                                                             |
+-----------------------------------------------------------------------------------------+
```

## Hello World example

This example demonstrates how to run a distributed function across multiple GPUs using the `@distributed` decorator.

The annotated function below runs on 8 processes, one per GPU on the node the notebook is attached to.

The function uses the `runtime` module to access the local and global GPU ranks.

```python
from serverless_gpu import distributed
from serverless_gpu import runtime as rt

@distributed(
    gpus=8,
    gpu_type='h100',
)
def hello_world(name: str) -> list[int]:
    if rt.get_local_rank() == 0:
        print('hello world', name)
    return rt.get_global_rank()

result = hello_world.distributed('SGC')
```

```python
assert result == [0, 1, 2, 3, 4, 5, 6, 7]
```

## Next steps

- [Best practices for Serverless GPU compute](<tracking_observability/_index.md>)
- [Troubleshoot issues on serverless GPU compute](<guides.md>)
- [Multi-GPU and multi-node distributed training](<gpu_distributed_training.md>)
- [Serverless GPU API documentation](https://api-docs.databricks.com/python/serverless_gpu/index.html)

## Example notebook

#### Get started: Serverless GPU compute with H100 GPUs

[Get notebook](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-api-h100-starter.html)
