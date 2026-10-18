---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/foundation_model_training"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Foundation Model Fine-tuning (EoL)

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/)

<!-- explainer:start -->
> **From Microsoft Learn** - This article provides an overview of Foundation Model Fine-tuning (now part of Databricks Model Training) that lets you customize a foundation model on your data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

Foundation Model Fine-tuning has reached end of life (EoL) and is no longer supported. The `databricks_genai` package and the Foundation Model Fine-tuning UI are no longer available.

For training and fine-tuning foundation models, Databricks recommends [AI Runtime](<ai_runtime.md>), which provides a serverless, GPU-backed environment.

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) in the following regions: `centralus`, `eastus`, `eastus2`, `northcentralus`, and `westus`.

With Foundation Model Fine-tuning (now part of Databricks Model Training), you can use your own data to customize a foundation model to optimize its performance for your specific application. By conducting fine-tuning or continuing training of a foundation model, you can train your own model using significantly less data, time, and compute resources than training a model from scratch.

With Databricks you have everything in a single platform: your own data to use for training, the foundation model to train, checkpoints saved to MLflow, and the model registered in Unity Catalog and ready to deploy.

See [Tutorial: Create and deploy a Foundation Model Fine-tuning run (EoL)](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/fine-tune-run-tutorial) to learn how to create a run using the Foundation Model Fine-tuning API, and then review the results and deploy the model using the Databricks UI and Model Serving.

## What is Foundation Model Fine-tuning?

Foundation Model Fine-tuning lets you use the Databricks API or UI to tune or further train a foundation model.

Using Foundation Model Fine-tuning, you can:

- Train a model with your custom data, with the checkpoints saved to MLflow. You retain complete control of the trained model.
- Automatically register the model to Unity Catalog, allowing easy deployment with model serving.
- Further train a completed, proprietary model by loading the weights of a previously trained model.

Databricks recommends that you try Foundation Model Fine-tuning if:

- You have tried few-shot learning and want better results.
- You have tried prompt engineering on an existing model and want better results.
- You want full ownership over a custom model for data privacy.
- You are latency-sensitive or cost-sensitive and want to use a smaller, cheaper model with your task-specific data.

## Supported tasks

Foundation Model Fine-tuning supports the following use cases:

- **Chat completion**: Recommended task. Train your model on chat logs between a user and an AI assistant. This format can be used both for actual chat logs, and as a standard format for question answering and conversational text. The text is automatically formatted into the appropriate format for the specific model. See [example chat templates](https://huggingface.co/docs/transformers/main/en/chat_templating) in the HuggingFace documentation for more information on templating.
- **Instruction fine-tuning**: Train your model on structured prompt-response data. Use this to adapt your model to a new task, change its response style, or add instruction-following capabilities. This task does not automatically apply any formatting to your data and is only recommended when custom data formatting is required.
- **Continued pre-training**: Train your model with additional text data. Use this to add new knowledge to a model or focus a model on a specific domain.

## Requirements

- A Databricks workspace in one of the following Azure regions: `centralus`, `eastus`, `eastus2`, `northcentralus`, or `westus`.
- Foundation Model Fine-tuning APIs installed using `pip install databricks_genai`.
- Databricks Runtime 12.2 LTS ML or above if your data is in a Delta table.

See [Prepare data for Foundation Model Fine-tuning (EoL)](<data_preparation.md>) for information about required input data formats.

## Recommended data size for model training

Databricks recommends initially training using one to four epochs. After evaluating your fine-tuned model, if you want the model outputs to be more similar to your training data, you can start to continue training by using one to two more epochs.

If the model performance significantly decreases on tasks not represented in your fine-tuning data, or if the model appears to output exact copies of your fine-tuning data, Databricks recommends reducing the number of training epochs.

For instruction fine-tuning and chat completion, you should provide enough tokens for at least one full context length of the model. For example, 131072 tokens for `meta-llama/Llama-3.2-3B-Instruct`.

For continued pre-training, Databricks recommends a minimum of 1.5 million tokens to get a higher quality model that learns your custom data.

## Supported models

The following table lists supported models. See [Model licenses](#license) for the applicable model license and acceptable use policy information.

To continue support of the most state-of-the-art models, Databricks might update supported models or retire older models.

| Model | Maximum context length | Notes |
| --- | --- | --- |
| `meta-llama/Llama-3.3-70B-Instruct` | 131072 |  |
| `meta-llama/Llama-3.2-1B` | 131072 |  |
| `meta-llama/Llama-3.2-1B-Instruct` | 131072 |  |
| `meta-llama/Llama-3.2-3B` | 131072 |  |
| `meta-llama/Llama-3.2-3B-Instruct` | 131072 |  |
| `meta-llama/Meta-Llama-3.1-70B` | 131072 |  |
| `meta-llama/Meta-Llama-3.1-70B-Instruct` | 131072 |  |
| `meta-llama/Meta-Llama-3.1-8B` | 131072 |  |
| `meta-llama/Meta-Llama-3.1-8B-Instruct` | 131072 |  |

### Model licenses

The following table provides the applicable model license and acceptable use policy information for the supported model families.

| Model family | License and acceptable use policy |
| --- | --- |
| Meta Llama 3.2 | Meta Llama 3.2 is licensed under the [LLAMA 3.2 Community License](https://github.com/meta-llama/llama-models/blob/main/models/llama3_2/LICENSE), Copyright © Meta Platforms, Inc. All Rights Reserved. Customers are responsible for ensuring their compliance with the terms of this license and the [Llama 3.2 Acceptable Use Policy](https://github.com/meta-llama/llama-models/blob/main/models/llama3_2/USE_POLICY.md). |
| Meta Llama 3.1 | Meta Llama 3.1 is licensed under the [LLAMA 3.1 Community License](https://github.com/meta-llama/llama-models/blob/main/models/llama3_1/LICENSE), Copyright © Meta Platforms, Inc. All Rights Reserved. Customers are responsible for ensuring compliance with applicable model licenses. |

## Use Foundation Model Fine-tuning

Foundation Model Fine-tuning is accessible using the `databricks_genai` SDK. The following example creates and launches a training run that uses data from Unity Catalog Volumes. See [Create a training run using the Foundation Model Fine-tuning API (EoL)](<create_fine_tune_run/_index.md>) for configuration details.

```python
from databricks.model_training import foundation_model as fm

model = 'meta-llama/Meta-Llama-3.1-8B-Instruct'
# UC Volume with JSONL formatted data
train_data_path = 'dbfs:/Volumes/main/mydirectory/ift/train.jsonl'
register_to = 'main.mydirectory'
run = fm.create(
  model=model,
  train_data_path=train_data_path,
  register_to=register_to,
)
```

See the [Instruction fine-tuning: Named Entity Recognition](https://notebooks.databricks.com/demos/llm-fine-tuning/index.html) demo notebook for an instruction fine-tuning example that walks through data preparation, fine-tuning training run configuration and deployment.

## Limitations

- Large datasets (10B+ tokens) are not supported due to compute availability.
- For continued pre-training, workloads are limited to 60-256MB files. Files larger than 1GB may cause longer processing times.
- Databricks strives to make the latest state-of-the-art models available for customization using Foundation Model Fine-tuning. As new models become available, access to older models from the API or UI might be removed, older models might be deprecated, or supported models updated. See [AI models maintenance policy](<../12_Unity_Gateway/retired_models_policy/_index.md>).

- To use Foundation Model Fine-tuning with an Azure Private Link enabled Databricks workspace, the workspace must be in the `eastus2` region.
- If you have Private Link set up on your storage, Databricks recommends using Unity Catalog tables.
- If you have firewalls enabled on the Azure Data Lake Storage account that stores your data in Unity Catalog, you need to allowlist traffic from the Databricks serverless data plane clusters to use Foundation Model Fine-tuning. Reach out to your Databricks account team for more information and possible custom solutions.
