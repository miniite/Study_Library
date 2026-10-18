---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_finetune_llama_unsloth/03_Load_and_format_the_training_datas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Finetune Llama-3.2-3B with Unsloth - Load and format the training dataset

[← Apply LoRA adapters for efficient fine-tuning](<02_Apply_LoRA_adapters_for_efficient.md>) · [Configure the supervised fine-tuning trainer →](<04_Configure_the_supervised_fine_tuni.md>) · section 3/5 of [Finetune Llama-3.2-3B with Unsloth](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Fine-tune Llama-3.2-3B with the Unsloth library and LoRA for parameter-efficient training on a single GPU on AI Runtime (serverless GPU).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Load the FineTome-100k dataset and prepare it for training. The data processing applies the Llama-3.1 chat template to format conversations, standardizes the ShareGPT format, and converts each conversation into tokenized text sequences suitable for supervised fine-tuning.

```python
from unsloth.chat_templates import get_chat_template

tokenizer = get_chat_template(
    tokenizer,
    chat_template = "llama-3.1",
)

def formatting_prompts_func(examples):
    convos = examples["conversations"]
    texts = [tokenizer.apply_chat_template(convo, tokenize = False, add_generation_prompt = False) for convo in convos]
    return { "text" : texts, }
pass

from datasets import load_dataset
dataset = load_dataset(DATASET_NAME, split = "train")
```

```python
from unsloth.chat_templates import standardize_sharegpt
dataset = standardize_sharegpt(dataset)
dataset = dataset.map(formatting_prompts_func, batched = True,)
```
