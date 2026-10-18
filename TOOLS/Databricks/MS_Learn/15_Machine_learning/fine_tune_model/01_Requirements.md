---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/fine_tune_model/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/fine-tune-model"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fine-tune Hugging Face models for a single GPU - Requirements

[← overview](<_index.md>) · [Set up the training configuration →](<02_Set_up_the_training_configuration.md>) · section 1/4 of [Fine-tune Hugging Face models for a single GPU](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to fine-tune a natural language processing model with Hugging Face Transformers on a single node GPU.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/fine-tune-model](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/fine-tune-model); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A single-node [cluster](<../../18_Compute/configure/_index.md>) with one GPU on the driver.
- The GPU version of Databricks Runtime 13.0 ML and above.
  - This example for fine-tuning requires the 🤗 Transformers, 🤗 Datasets, and 🤗 Evaluate packages which are included in Databricks Runtime 13.0 ML and above.
- MLflow 2.3.
- [Data prepared and loaded for fine-tuning a model with transformers](<../load_data_8511d6.md>).

## Tokenize a Hugging Face dataset

Hugging Face Transformers models expect tokenized input, rather than the text in the downloaded data. To ensure compatibility with the base model, use an [AutoTokenizer](https://huggingface.co/docs/transformers/v4.26.1/en/autoclass_tutorial#autotokenizer) loaded from the base model. Hugging Face `datasets` allows you to directly apply the tokenizer consistently to both the training and testing data.

For example:

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained(base_model)
def tokenize_function(examples):
    return tokenizer(examples["text"], padding=False, truncation=True)

train_test_tokenized = train_test_dataset.map(tokenize_function, batched=True)
```
