---
id: "TOOLS/Databricks/MS_Learn/18_Compute/gpu/04_Databricks_Container_Services_on_G"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/gpu"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# GPU-enabled compute - Databricks Container Services on GPU compute

[← NVIDIA GPU driver, CUDA, and cuDNN](<03_NVIDIA_GPU_driver_CUDA_and_cuDNN.md>) · [overview ↑](<_index.md>) · section 4/4 of [GPU-enabled compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn about GPU-enabled Azure Databricks compute, when to use them, what they require, and how to create them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/gpu](https://learn.microsoft.com/en-us/azure/databricks/compute/gpu); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

You can use [Databricks Container Services](<../custom_containers/_index.md>) on compute with GPUs to create portable deep learning environments with customized libraries. See [Databricks Container Services for dedicated compute](<../custom_containers/_index.md>) for instructions.

To create custom images for GPU compute, you must select a standard runtime version instead of Databricks Runtime ML for GPU. When you select **Use your own Docker container**, you can choose GPU compute with a standard runtime version. The custom images for GPU are based on the [official CUDA containers](https://hub.docker.com/r/nvidia/cuda/), which is different from Databricks Runtime ML for GPU.

When you create custom images for GPU compute, you cannot change the NVIDIA driver version because it must match the driver version on the host machine.

The `databricksruntime` [Docker Hub](https://hub.docker.com/u/databricksruntime) contains example base images with GPU capability. The Dockerfiles used to generate these images are located in the [example containers GitHub repository](https://github.com/databricks/containers/tree/master/ubuntu/gpu), which also has details on what the example images provide and how to customize them.
