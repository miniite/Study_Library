---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_rl_gemma4_2b"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-rl-gemma4-2b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Reinforcement learning of Gemma4-2B

**Learn page, split into 7 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-rl-gemma4-2b)

<!-- explainer:start -->
> **From Microsoft Learn** - Post-train the Gemma4-2B language model with Group Relative Policy Optimization (GRPO) on AI Runtime (serverless GPU) using Unsloth and Low-Rank Adaptation (LoRA) on a single H100.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-rl-gemma4-2b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-rl-gemma4-2b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-rl-gemma4-2b.html)

Post-train the **Gemma4-2B** (`unsloth/gemma-4-E2B-it`) large language model (LLM) with reinforcement learning on AI Runtime (serverless GPU). This example uses **Group Relative Policy Optimization (GRPO)** to teach the model to solve Sudoku puzzles: the model writes a solver strategy, and reward functions score it for producing valid, non-cheating solutions. It runs end-to-end on a single H100 GPU and shows you how to:

- Load Gemma4-2B with **Low-Rank Adaptation (LoRA)** adapters using [Unsloth](https://github.com/unslothai/unsloth) for memory-efficient reinforcement learning
- Define a reinforcement learning environment and **reward functions** that score the model's generated strategies
- Train the policy with the **GRPO** trainer (built on [Transformer Reinforcement Learning (TRL)](https://huggingface.co/docs/trl))
- Run inference with the trained model and save the LoRA adapters

**Key concepts:**

- [GRPO](https://unsloth.ai/docs/get-started/reinforcement-learning-rl-guide): A reinforcement learning algorithm that optimizes a policy from group-relative rewards, without training a separate value model
- [LoRA](https://arxiv.org/abs/2106.09685): Trains a small set of adapter weights instead of the full model to reduce memory use
- [Unsloth](https://github.com/unslothai/unsloth): A library for memory-efficient LLM fine-tuning and reinforcement learning

Note

This example requires the AI Runtime environment version 6 or above.

## Sections (read in order)

1. [Connect to serverless GPU compute + Install libraries](<01_Connect_to_serverless_GPU_compute.md>)
2. [Implement the Sudoku game](<02_Implement_the_Sudoku_game.md>)
3. [Set up the reinforcement learning environment](<03_Set_up_the_reinforcement_learning.md>)
4. [Run generated code](<04_Run_generated_code.md>)
5. [Set up the data and reinforcement learning task](<05_Set_up_the_data_and_reinforcement.md>)
6. [Define reward functions](<06_Define_reward_functions.md>)
7. [Prepare the dataset](<07_Prepare_the_dataset.md>)
