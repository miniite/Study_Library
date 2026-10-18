---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/data_preparation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/data-preparation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare data for Foundation Model Fine-tuning (EoL)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/data-preparation)

<!-- explainer:start -->
> **From Microsoft Learn** - This article explains the input data format requirements for Foundation Model Fine-tuning (now part of Databricks Model Training).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/data-preparation](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/data-preparation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

Foundation Model Fine-tuning has reached end of life (EoL) and is no longer supported. The `databricks_genai` package and the Foundation Model Fine-tuning UI are no longer available.

For training and fine-tuning foundation models, Databricks recommends [AI Runtime](<ai_runtime.md>), which provides a serverless, GPU-backed environment.

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) in the following regions: `centralus`, `eastus`, `eastus2`, `northcentralus`, and `westus`.

This article describes the accepted training and evaluation data file formats for Foundation Model Fine-tuning (now part of Databricks Model Training).

## Notebook: Data validation for training runs

The following notebook shows how to validate your data. It is designed to run independently before you begin training. It validates that your data is in the correct format for Foundation Model Fine-tuning and includes code to help you estimate costs during the training run by tokenizing your raw dataset.

#### Validate data for training runs notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/large-language-models/validate-data-estimate-tokens.html)

## Prepare data for chat completion

For chat completion tasks, chat-formatted data must be in a .jsonl file, where each line is a separate JSON object representing a single chat session. Each chat session is represented as a JSON object with a single key, `messages`, that maps to an array of message objects. To train on chat data, provide the `task_type = 'CHAT_COMPLETION'` when you [create your training run](<create_fine_tune_run/_index.md>).

Messages in chat format are automatically formatted according to the model's [chat template](https://huggingface.co/docs/transformers/main/en/chat_templating), so there is no need to add special chat tokens to manually signal the beginning or end of a chat turn. An example of a model that uses a custom chat template is [Meta Llama 3.1 8B Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct).

Each message object in the array represents a single message in the conversation and has the following structure:

- `role`: A string indicating the author of the message. Possible values are `system`, `user`, and `assistant`. If the role is `system`, it must be the first chat in the messages list. There must be at least one message with the role `assistant`, and any messages after the (optional) system prompt must alternate roles between user/assistant. There must not be two adjacent messages with the same role. The last message in the `messages` array must have the role `assistant`.
- `content`: A string containing the text of the message.

Note

Mistral models do not accept `system` roles in their data formats.

The following is a chat-formatted data example:

```json
{
  "messages": [
    { "role": "system", "content": "A conversation between a user and a helpful assistant." },
    { "role": "user", "content": "Hi there. What's the capital of the moon?" },
    {
      "role": "assistant",
      "content": "This question doesn't make sense as nobody currently lives on the moon, meaning it would have no government or political institutions. Furthermore, international treaties prohibit any nation from asserting sovereignty over the moon and other celestial bodies."
    }
  ]
}
```

## Prepare data for continued pre-training

For [continued pre-training](<foundation_model_training.md#tasks>) tasks, the training data is your unstructured text data. The training data must be in a Unity Catalog volume containing .txt files. Each .txt file is treated as a single sample. If your .txt files are in a Unity Catalog volume folder, those files are also obtained for your training data. Any non-txt files in the volume are ignored. See [Work with files in Unity Catalog volumes](<../06_Data_guides/volume_files/_index.md>).

The following image shows example .txt files in a Unity Catalog volume. To use this data in your continued pre-training run configuration, set `train_data_path = "dbfs:/Volumes/main/finetuning/cpt-data"` and set `task_type = 'CONTINUED_PRETRAIN'`.

![UC Volume with continued pre-training dataset file examples](<../_media/cpt_data_example_bf794e_09789c.png>)

## Format data yourself

Warning

The guidance in this section is not recommended, but available for scenarios where custom data formatting is required.

Databricks strongly recommends using [chat-formatted data](#chat) so the proper formatting is automatically applied to your data based on the model you are using.

Foundation Model Fine-tuning allows you to do data formatting yourself. Any data formatting must be applied when training and serving your model. To train your model using your formatted data, set `task_type = 'INSTRUCTION_FINETUNE'` when you create your training run.

The training and evaluation data must be in one of the following schemas:

- Prompt and response pairs.

  ```json
  { "prompt": "your-custom-prompt", "response": "your-custom-response" }
  ```
- Prompt and completion pairs.

  ```json
  { "prompt": "your-custom-prompt", "completion": "your-custom-response" }
  ```

Important

Prompt-response and prompt-completion are **not** [templated](https://huggingface.co/docs/transformers/main/en/chat_templating), so any model-specific templating, such as Mistral's [instruct formatting](https://huggingface.co/mistralai/Mistral-7B-Instruct-v0.2#instruction-format) must be performed as a preprocessing step.

### Supported data formats

The following are supported data formats:

- A Unity Catalog Volume with a `.jsonl` file. The training data must be in JSONL format, where each line is a valid JSON object. The following example shows a prompt and response pair example:

  ```json
  {
    "prompt": "What is Databricks?",
    "response": "Databricks is a cloud-based data engineering platform that provides a fast, easy, and collaborative way to process large-scale data."
  }
  ```
- A Delta table that adheres to one of the accepted schemas mentioned above. For Delta tables, you must provide a `data_prep_cluster_id` parameter for data processing. See [Configure a training run](<create_fine_tune_run/_index.md>).
- A public Hugging Face dataset.

  If you use a public Hugging Face dataset as your training data, specify the full path with the split, for example, `mosaicml/instruct-v3/train and mosaicml/instruct-v3/test`. This accounts for datasets that have different split schemas. Nested datasets from Hugging Face are not supported.

  For a more extensive example, see the `mosaicml/dolly_hhrlhf` dataset on Hugging Face.

  The following example rows of data are from the `mosaicml/dolly_hhrlhf` dataset.

  ```json
  {"prompt": "Below is an instruction that describes a task. Write a response that appropriately completes the request. ### Instruction: what is Databricks? ### Response: ","response": "Databricks is a cloud-based data engineering platform that provides a fast, easy, and collaborative way to process large-scale data."}
  {"prompt": "Below is an instruction that describes a task. Write a response that appropriately completes the request. ### Instruction: Van Halen famously banned what color M&Ms in their rider? ### Response: ","response": "Brown."}
  ```
