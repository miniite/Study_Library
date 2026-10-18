---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/distributed_training/03_Migrate_from_serverless_gpu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training in notebooks - Migrate from `serverless_gpu`

[← How the `@distributed` decorator works](<02_How_the_distributed_decorator_work.md>) · [Coming from TorchDistributor →](<04_Coming_from_TorchDistributor.md>) · section 3/7 of [Distributed training in notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Run distributed training across 8 H100 GPUs on AI Runtime with the Databricks AI Runtime SDK. The @distributed decorator supports PyTorch DDP, FSDP, and DeepSpeed with no cluster management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `serverless_gpu` package is deprecated and no longer receives new features. Starting in GPU environment version 6, the Databricks AI Runtime SDK (`databricks-sdk-air`) replaces it and provides equivalent APIs, with renamed arguments, under the `databricks.air` namespace. The package you use depends on the GPU environment version:

- Version 5 and below: Include only `serverless_gpu`. Continue to use `serverless_gpu` on these versions.
- Version 6: Includes both packages, but only the AI Runtime SDK receives updates. Version 6 is the last GPU environment version that includes `serverless_gpu`.

The AI Runtime SDK is a separate package from the Databricks SDK for Python (`databricks-sdk`).

|  | `serverless_gpu` (deprecated) | AI Runtime SDK (`databricks.air`) |
| --- | --- | --- |
| GPU environment versions | 6 and below | 6 and above |
| Import | `from serverless_gpu import distributed, ray_init` | `from databricks.air import distributed, ray_init` |
| GPU count argument | `gpus` | `num_accelerators` |
| GPU type argument | `gpu_type` (`GPUType`) | `accelerator_type` (`AcceleratorType`) |
| GPU type values | `"A10"`, `"H100"`, `"B300"` | `"GPU_1xA10"`, `"GPU_1xH100"`, `"GPU_8xH100"`, `"GPU_8xB300"` |
| Data loading and checkpointing module | `serverless_gpu.data` | `databricks.air.data`. See [Load data on AI Runtime](<../dataloading.md>). |

To migrate a notebook:

1. Connect the notebook to GPU environment version 6 or above, which includes the AI Runtime SDK.
2. Change imports from `serverless_gpu` to `databricks.air`.
3. Rename `gpus` to `num_accelerators` and `gpu_type` to `accelerator_type`, and use the new accelerator type values. The old argument names and GPU type values still work in `databricks.air` but emit a `FutureWarning`. Support will end in GPU environment version 7.

Tip

Tell [Genie Code](<../../11_Genie/genie_code.md>) to do this for you:

```
Migrate this notebook from the serverless_gpu SDK to the AI Runtime SDK.
```

For Databricks CLI workloads that use `databricks.air.data`, add `databricks-sdk-air[data]` to the workload's [`environment.dependencies`](<../yaml_config/_index.md>).
