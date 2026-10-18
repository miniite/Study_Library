---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_rl_gemma4_2b/01_Connect_to_serverless_GPU_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-rl-gemma4-2b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Reinforcement learning of Gemma4-2B - Connect to serverless GPU compute + Install libraries

[← overview](<_index.md>) · [Implement the Sudoku game →](<02_Implement_the_Sudoku_game.md>) · section 1/7 of [Reinforcement learning of Gemma4-2B](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Post-train the Gemma4-2B language model with Group Relative Policy Optimization (GRPO) on AI Runtime (serverless GPU) using Unsloth and Low-Rank Adaptation (LoRA) on a single H100.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-rl-gemma4-2b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-rl-gemma4-2b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Connect to serverless GPU compute

This notebook requires serverless GPU compute. To connect:

1. Click the notebook's compute selector in the top right and select **Serverless GPU**.
2. On the right side, click the environment button.
3. Select **H100** as the **Accelerator**.
4. Choose **AI v6** from the base environment.
5. Click **Apply**.

## Task: solve Sudoku with reinforcement learning

The goal is to make Gemma4-2B learn to solve Sudoku puzzles using GRPO. The model devises a strategy to fill in empty cells, and the reward functions score it for correct placements and for completing valid puzzles.

This example uses [Unsloth](https://github.com/unslothai/unsloth) for memory-efficient reinforcement learning on Gemma4-2B. The next cell installs it along with its supporting dependencies.

```python
%pip install unsloth==2026.9.4
```

```python
%%capture
!pip install --no-deps --upgrade timm # For Gemma 4 vision/audio
```

### Load Gemma4-2B with Unsloth

```python
from unsloth import FastVisionModel
import torch
max_seq_length = 4096 # Can increase for longer reasoning traces
lora_rank = 32 # Larger rank = smarter, but slower

gemma4_models = [
    # Gemma-4 instruct models:
    "unsloth/gemma-4-E2B-it",
    "unsloth/gemma-4-E4B-it",
    "unsloth/gemma-4-31B-it",
    "unsloth/gemma-4-26B-A4B-it",
    # Gemma-4 base models:
    "unsloth/gemma-4-E2B",
    "unsloth/gemma-4-E4B",
    "unsloth/gemma-4-31B",
    "unsloth/gemma-4-26B-A4B",
] # More models at https://huggingface.co/unsloth

model, tokenizer = FastVisionModel.from_pretrained(
    model_name = "unsloth/gemma-4-E2B-it",
    max_seq_length = max_seq_length,
    load_in_4bit = False, # False for LoRA 16bit
    fast_inference = False, # Enable vllm fast inference
)
```

For efficient reinforcement learning, this example uses [LoRA](https://arxiv.org/abs/2106.09685) to train adapter weights instead of the full model, which reduces memory use.

```python
model = FastVisionModel.get_peft_model(
    model,
    r = lora_rank, # Suggested values: 8, 16, 32, 64, or 128
    target_modules = [
        "q_proj", "k_proj", "v_proj", "o_proj",
        "gate_proj", "up_proj", "down_proj",
    ],
    lora_alpha = lora_rank*2, # *2 speeds up training
    use_gradient_checkpointing = "unsloth", # Reduces memory usage
    random_state = 3407,
)
```
