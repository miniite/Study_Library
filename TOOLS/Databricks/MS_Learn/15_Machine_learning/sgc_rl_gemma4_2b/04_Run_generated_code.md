---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_rl_gemma4_2b/04_Run_generated_code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-rl-gemma4-2b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Reinforcement learning of Gemma4-2B - Run generated code

[← Set up the reinforcement learning environment](<03_Set_up_the_reinforcement_learning.md>) · [Set up the data and reinforcement learning task →](<05_Set_up_the_data_and_reinforcement.md>) · section 4/7 of [Reinforcement learning of Gemma4-2B](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Post-train the Gemma4-2B language model with Group Relative Policy Optimization (GRPO) on AI Runtime (serverless GPU) using Unsloth and Low-Rank Adaptation (LoRA) on a single H100.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-rl-gemma4-2b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-rl-gemma4-2b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before running a generated Python function, verify that it does not access disallowed global variables or external modules. This check helps prevent reward hacking.

The following code passes `check_python_modules` because it does not import external modules:

```python
from unsloth import check_python_modules, create_locked_down_function

# Test safe code
sample = """
def strategy(board, initial):
    for r in range(9):
        for c in range(9):
            if board[r][c] == 0:
                return (r, c, 1)
    return (0, 0, 1)
"""

ok, info = check_python_modules(sample)
print("Safe Python code?", ok)
print(info)
```

The following code imports `numpy`, so `check_python_modules` rejects it:

```python
sample = """
def strategy(board, initial):
    import numpy as np
    return (0, 0, 1)
"""

ok, info = check_python_modules(sample)
print("Safe Python code?", ok)
print(info)
```
