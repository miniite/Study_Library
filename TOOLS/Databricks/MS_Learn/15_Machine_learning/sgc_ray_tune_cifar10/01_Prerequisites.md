---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_ray_tune_cifar10/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-ray-tune-cifar10"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tune a CIFAR-10 model with Ray Tune - Prerequisites

[← overview](<_index.md>) · [Import libraries and configure the search →](<02_Import_libraries_and_configure_the.md>) · section 1/6 of [Tune a CIFAR-10 model with Ray Tune](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Tune a PyTorch image classifier on CIFAR-10 with Ray Tune, concurrent GPU trials, and early stopping.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-ray-tune-cifar10](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-ray-tune-cifar10); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Connect this notebook to AI Runtime GPU compute:

1. Select **Connect** at the top of the notebook.
2. Select **Serverless GPU**.
3. In the **Environment** side panel, set **Accelerator** to **1xA10**.
4. Select **AI v6** as the base environment.
5. Select **Apply**, then select **Confirm**.

AI v6 includes Ray, PyTorch, and torchvision, so this example does not install additional packages. The first run downloads the CIFAR-10 dataset.

## Initialize Ray

Start Ray for the notebook session with `ray_init()`. The function prints a dashboard link that works through the Databricks driver proxy.

```python
import ray
from serverless_gpu import ray_init

ray_init()

cluster_resources = ray.cluster_resources()
if cluster_resources.get("GPU", 0) < 1:
    raise RuntimeError(
        "Ray did not detect a GPU. Attach the notebook to 1xA10 compute, then rerun it."
    )
cluster_resources
```
