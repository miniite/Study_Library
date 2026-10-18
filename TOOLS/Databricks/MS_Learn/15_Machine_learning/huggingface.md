---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/huggingface"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are Hugging Face Transformers?

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/)

<!-- explainer:start -->
> **From Microsoft Learn** - This article provides an introduction to Hugging Face Transformers on Azure Databricks. It includes guidance on why to use Hugging Face Transformers and how to install it on your cluster.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides an introduction to Hugging Face Transformers on Azure Databricks. It includes guidance on why to use Hugging Face Transformers and how to install it on your cluster.

## Background for Hugging Face Transformers

[Hugging Face Transformers](https://huggingface.co/docs/transformers/index) is an open-source framework for deep learning created by Hugging Face. It provides APIs and tools to download state-of-the-art pre-trained models and further tune them to maximize performance. These models support common tasks in different modalities, such as natural language processing, computer vision, audio, and multi-modal applications.

Note

[Apache License 2.0](https://github.com/huggingface/transformers/blob/main/LICENSE).

[Databricks Runtime for Machine Learning](<machine_learning.md>) includes Hugging Face `transformers` in Databricks Runtime 10.4 LTS ML and above, and includes Hugging Face [datasets](https://huggingface.co/docs/datasets/index), [accelerate](https://huggingface.co/docs/accelerate/index), and [evaluate](https://huggingface.co/docs/evaluate/index) in Databricks Runtime 13.0 ML and above.

To check which version of Hugging Face is included in your configured Databricks Runtime ML version, see the Python libraries section on the relevant [release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/).

## Why use Hugging Face Transformers?

For many applications, such as sentiment analysis and text summarization, pre-trained models work well without any additional model training.

Hugging Face Transformers pipelines encode best practices and have default models selected for different tasks, making it easy to get started. Pipelines make it easy to use GPUs when available and allow batching of items sent to the GPU for better throughput performance.

Hugging Face provides:

- A [model hub](https://huggingface.co/models) containing many pre-trained models.
- The [🤗 Transformers library](https://huggingface.co/docs/transformers/index) that supports the download and use of these models for NLP applications and fine-tuning. It is common to need both a tokenizer and a model for natural language processing tasks.
- [🤗 Transformers pipelines](https://huggingface.co/docs/transformers/v4.26.1/en/pipeline_tutorial) that have a simple interface for most natural language processing tasks.

## Install `transformers`

If the Databricks Runtime version on your cluster does not include Hugging Face `transformers`, you can install the latest Hugging Face `transformers` library as a [Databricks PyPI library](<../18_Compute/libraries/_index.md>).

```bash
  %pip install transformers
```

## Install model dependencies

Different models may have different dependencies. Databricks recommends that you use [%pip magic commands](<../18_Compute/notebooks_python_libraries/02_Manage_libraries_with_pip_commands.md#manage-libraries-with-pip-commands>) to install these dependencies as needed.

The following are common dependencies:

- `librosa`: supports decoding audio files.
- `soundfile`: required while generating some audio datasets.
- `bitsandbytes`: required when using `load_in_8bit=True`.
- `SentencePiece`: used as the tokenizer for NLP models.
- `timm`: required by [DetrForSegmentation](https://huggingface.co/docs/transformers/v4.27.2/en/model_doc/detr#transformers.DetrForSegmentation).

## Single node training

To test and migrate single-machine workflows, use a [Single Node cluster](<../18_Compute/configure/_index.md>).

## Additional resources

The following articles include example notebooks and guidance for how to use Hugging Face `transformers` for large language model (LLM) fine-tuning and model inference on Azure Databricks.

- [Prepare data for fine tuning Hugging Face models](<load_data_8511d6.md>)
- [Fine-tune Hugging Face models for a single GPU](<fine_tune_model/_index.md>)
