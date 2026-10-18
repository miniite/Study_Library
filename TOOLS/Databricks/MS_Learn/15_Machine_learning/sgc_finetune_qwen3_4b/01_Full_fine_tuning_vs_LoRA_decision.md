---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_finetune_qwen3_4b/01_Full_fine_tuning_vs_LoRA_decision"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3-4b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Full fine-tuning of Qwen3-4B - Full fine-tuning vs LoRA decision matrix

[← overview](<_index.md>) · [Configuration setup →](<02_Configuration_setup.md>) · section 1/5 of [Full fine-tuning of Qwen3-4B](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Full-weight fine-tune the Qwen3-4B large language model on a single H100 GPU with AI Runtime (serverless GPU) for maximum model customization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3-4b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3-4b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This notebook uses **full fine-tuning**, which updates all model parameters. The alternative, [LoRA (Low-Rank Adaptation)](https://arxiv.org/abs/2106.09685), freezes the base model and trains only small adapter layers.

| Scenario | Recommendation | Reason |
| --- | --- | --- |
| Major model behavior change | Full fine-tuning | Updates all parameters for fundamental changes to model behavior |
| Highest possible quality on a single task | Full fine-tuning | No low-rank approximation, so the model has full capacity to adapt |
| Limited GPU memory | LoRA | Fits larger models in memory by training only ~1% of parameters |
| Multiple task-specific adapters | LoRA | Swap different adapters on the same base model |

Full fine-tuning a 4B-parameter model requires significantly more GPU memory than LoRA because optimizer state and gradients are maintained for every parameter. This notebook uses **BF16 mixed precision** and **gradient checkpointing** so the training fits on a single H100 (80 GB) GPU.

## Connect to serverless GPU compute

To connect to serverless GPU compute:

1. Click the **Connect** drop-down menu in the notebook and select **Serverless GPU**.
2. Choose a **1x H100** GPU as the accelerator.
3. Open the **Environment** panel and choose **AI v6** as the base environment.
4. Click **Apply**.

For more information, see the [GPU compute documentation](<../../18_Compute/gpu/_index.md>).

## Import libraries

The Databricks AI v6 environment already includes all the libraries required for this example (such as `trl`, `transformers`, `datasets`, and `mlflow`), so no additional installation is needed.

The next cell imports the required libraries for model training, dataset handling, and MLflow tracking.

```python
from datasets import load_dataset
from transformers import AutoModelForCausalLM, AutoTokenizer
from trl import (
    SFTConfig,
    SFTTrainer,
    setup_chat_format
)
import torch
import mlflow
```
