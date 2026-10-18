---
id: "TOOLS/Databricks/MS_Learn/18_Compute/gpu/03_NVIDIA_GPU_driver_CUDA_and_cuDNN"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/gpu"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# GPU-enabled compute - NVIDIA GPU driver, CUDA, and cuDNN

[← GPU scheduling](<02_GPU_scheduling.md>) · [Databricks Container Services on GPU compute →](<04_Databricks_Container_Services_on_G.md>) · section 3/4 of [GPU-enabled compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn about GPU-enabled Azure Databricks compute, when to use them, what they require, and how to create them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/gpu](https://learn.microsoft.com/en-us/azure/databricks/compute/gpu); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks installs the NVIDIA driver and libraries required to use GPUs on Spark driver and worker instances:

- [CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit), installed under `/usr/local/cuda`.
- [cuDNN](https://developer.nvidia.com/cudnn): NVIDIA CUDA Deep Neural Network Library.
- [NCCL](https://developer.nvidia.com/nccl): NVIDIA Collective Communications Library.

The version of the NVIDIA driver included is 535.54.03, which supports CUDA 11.0. For the [NV A10 v5 instance type series](https://learn.microsoft.com/en-us/azure/virtual-machines/nva10v5-series), the version of the NVIDIA driver included is `535.154.05`.

For the versions of the libraries included, see the [release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) for the specific Databricks Runtime version you are using.

Note

This software contains source code provided by NVIDIA Corporation. Specifically, to support GPUs, Azure Databricks includes code from [CUDA Samples](https://docs.nvidia.com/cuda/eula/#nvidia-cuda-samples-preface).

### NVIDIA End User License Agreement (EULA)

When you select a GPU-enabled “Databricks Runtime Version” in Azure Databricks, you implicitly agree to the terms and conditions outlined in the
NVIDIA EULA with respect to the CUDA, cuDNN, and Tesla libraries,
and the [NVIDIA End User License Agreement (with NCCL Supplement)](https://docs.nvidia.com/deeplearning/sdk/nccl-sla/index.html#supplement/) for the NCCL library.
