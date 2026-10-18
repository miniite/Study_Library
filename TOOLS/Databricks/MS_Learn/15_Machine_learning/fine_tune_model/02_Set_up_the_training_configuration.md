---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/fine_tune_model/02_Set_up_the_training_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/fine-tune-model"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fine-tune Hugging Face models for a single GPU - Set up the training configuration

[← Requirements](<01_Requirements.md>) · [Train and log to MLflow →](<03_Train_and_log_to_MLflow.md>) · section 2/4 of [Fine-tune Hugging Face models for a single GPU](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to fine-tune a natural language processing model with Hugging Face Transformers on a single node GPU.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/fine-tune-model](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/fine-tune-model); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Hugging Face training configuration tools can be used to configure a [Trainer](https://huggingface.co/docs/transformers/main_classes/trainer). The Trainer classes require the user to provide:

- Metrics
- A base model
- A training configuration

You can configure evaluation metrics in addition to the default `loss` metric that the `Trainer` computes. The following example demonstrates adding `accuracy` as a metric:

```python
import numpy as np
import evaluate
metric = evaluate.load("accuracy")
def compute_metrics(eval_pred):
    logits, labels = eval_pred
    predictions = np.argmax(logits, axis=-1)
    return metric.compute(predictions=predictions, references=labels)
```

Use the [Auto Model classes for NLP](https://huggingface.co/docs/transformers/v4.26.1/en/model_doc/auto#natural-language-processing) to load the appropriate model for your task.

For text classification, use [AutoModelForSequenceClassification](https://huggingface.co/docs/transformers/v4.26.1/en/model_doc/auto#transformers.AutoModelForSequenceClassification) to load a base model for text classification. When creating the model, provide the number of classes and the label mappings created during dataset preparation.

```python
from transformers import AutoModelForSequenceClassification
model = AutoModelForSequenceClassification.from_pretrained(
        base_model,
        num_labels=len(label2id),
        label2id=label2id,
        id2label=id2label
        )
```

Next, create the training configuration. The [TrainingArguments](https://huggingface.co/docs/transformers/v4.26.1/en/main_classes/trainer#transformers.TrainingArguments) class allows you to specify the output directory, evaluation strategy, learning rate, and other parameters.

```python
from transformers import TrainingArguments, Trainer
training_args = TrainingArguments(output_dir=training_output_dir, evaluation_strategy="epoch")
```

Using a [data collator](https://huggingface.co/docs/transformers/v4.26.1/en/main_classes/data_collator) batches input in training and evaluation datasets. [DataCollatorWithPadding](https://huggingface.co/docs/transformers/v4.26.1/en/main_classes/data_collator#transformers.DataCollatorWithPadding) gives good baseline performance for text classification.

```python
from transformers import DataCollatorWithPadding
data_collator = DataCollatorWithPadding(tokenizer)
```

With all of these parameters constructed, you can now create a `Trainer`.

```python
trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=train_test_dataset["train"],
    eval_dataset=train_test_dataset["test"],
    compute_metrics=compute_metrics,
    data_collator=data_collator,
)
```
