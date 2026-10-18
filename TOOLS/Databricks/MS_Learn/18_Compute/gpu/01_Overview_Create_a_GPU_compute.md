---
id: "TOOLS/Databricks/MS_Learn/18_Compute/gpu/01_Overview_Create_a_GPU_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/gpu"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# GPU-enabled compute - Overview + Create a GPU compute

[← overview](<_index.md>) · [GPU scheduling →](<02_GPU_scheduling.md>) · section 1/4 of [GPU-enabled compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn about GPU-enabled Azure Databricks compute, when to use them, what they require, and how to create them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/gpu](https://learn.microsoft.com/en-us/azure/databricks/compute/gpu); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Overview

Azure Databricks supports compute accelerated with graphics processing units (GPUs).
This article describes how to create compute with GPU-enabled instances and describes
the GPU drivers and libraries installed on those instances.

To learn more about deep learning on GPU-enabled compute, see [Deep learning](<../../15_Machine_learning/deep_learning.md>).

Creating a GPU compute is similar to creating any compute. Keep in mind the following:

- The **Machine learning** checkbox must be checked. The GPU ML version is chosen automatically based on the worker type.
- The **Photon acceleration** checkbox must be unchecked. Photon is not supported with GPU instance types.
- The **Worker type** must be a GPU instance type.
- The **Single node** checkbox can be checked to get a single GPU instance.

The process for configuring GPU instances using the [Clusters API](https://docs.databricks.com/api/workspace/clusters/create) varies depending on whether the `kind` field is set. `kind` determines whether your request uses the [simple form](<../simple_form.md>) specification:

- If `kind = CLASSIC_PREVIEW`, set `"use_ml_runtime": true`.
- If you don't set the `kind` field, set `spark_version` to a GPU-enabled version, such as **15.4.x-gpu-ml-scala2.12**.

### Supported instance types

Warning

Azure Databricks is deprecating will no longer support spinning up compute using NC v3 instance type series since Azure is deprecating [Nc24rs by March 31, 2025](https://learn.microsoft.com/en-us/azure/virtual-machines/ncv3-nc24rs-retirement) and [NC6s\_v3, NC12s\_v3, and NC24s\_v3 by September 30, 2025](https://learn.microsoft.com/en-us/azure/virtual-machines/ncv3-nc6s-nc12s-nc24s-retirement).

Azure Databricks supports the following instance types:

#### NCads\_H100\_v5

- GPU Type: NVIDIA H100 NVL GPU

| Instance Name | Number of GPUs | GPU Memory | vCPUs | CPU Memory |
| --- | --- | --- | --- | --- |
| **Standard\_NC40ads\_H100\_v5** | 1 | 94GB | 40 | 320GB |
| **Standard\_NC80adis\_H100\_v5** | 2 | 94GB x 2 | 80 | 640GB |

#### NC\_A100\_v4

- GPU Type: NVIDIA A100 PCIe GPU

| Instance Name | Number of GPUs | GPU Memory | vCPUs | CPU Memory |
| --- | --- | --- | --- | --- |
| **Standard\_NC24ads\_A100\_v4** | 1 | 80GB | 24 | 220GB |
| **Standard\_NC48ads\_A100\_v4** | 1 | 80GB x 2 | 48 | 440GB |
| **Standard\_NC96ads\_A100\_v4** | 1 | 80GB x 4 | 96 | 880GB |

#### NDasrA100\_v4

- GPU Type: NVIDIA Ampere A100 40GB Tensor Core GPU

| Instance Name | Number of GPUs | GPU Memory | vCPUs | CPU Memory |
| --- | --- | --- | --- | --- |
| **Standard\_ND96asr\_v4** | 8 | 40GB x 8 | 96 | 900GB |

#### NVadsA10\_v5

- GPU Type: NVIDIA A10 GPU

| Instance Name | Number of GPUs | GPU Memory | vCPUs | CPU Memory |
| --- | --- | --- | --- | --- |
| **Standard\_NV36ads\_A10\_v5** | 1 | 24GB | 36 | 440GB |
| **Standard\_NV36adms\_A10\_v5** | 1 | 24GB | 36 | 880GB |
| **Standard\_NV72ads\_A10\_v5** | 2 | 24GB x 2 | 72 | 880GB |

#### NCasT4\_v3

- GPU Type: NVIDIA T4 GPU

| Instance Name | Number of GPUs | GPU Memory | vCPUs | CPU Memory |
| --- | --- | --- | --- | --- |
| **Standard\_NC4as\_T4\_v3** | 1 | 16GB | 4 | 28GB |
| **Standard\_NC8as\_T4\_v3** | 1 | 16GB | 8 | 56GB |
| **Standard\_NC16as\_T4\_v3** | 1 | 16GB | 16 | 110GB |
| **Standard\_NC64as\_T4\_v3** | 4 | 16GB x 4 | 64 | 440GB |

#### NC\_v3

- GPU Type: NVIDIA Tesla V100 GPU

| Instance Name | Number of GPUs | GPU Memory | vCPUs | CPU Memory |
| --- | --- | --- | --- | --- |
| **Standard\_NC6s\_v3** | 1 | 16GB | 6 | 112GB |
| **Standard\_NC12s\_v3** | 2 | 16GB x 2 | 12 | 224GB |
| **Standard\_NC24s\_v3** | 4 | 16GB x 4 | 24 | 448GB |
| **Standard\_NC24rs\_v3** | 4 | 16GB x 4 | 24 | 448GB |

See [Azure Databricks Pricing](https://azure.microsoft.com/pricing/details/databricks/#instances)
for an up-to-date list of supported GPU instance types and their availability regions.
Your Azure Databricks deployment must reside in a supported region to launch GPU-enabled compute.
