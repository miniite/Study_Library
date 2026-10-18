---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/fine_tune_model/04_Troubleshoot_common_CUDA_errors"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/fine-tune-model"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fine-tune Hugging Face models for a single GPU - Troubleshoot common CUDA errors

[← Train and log to MLflow](<03_Train_and_log_to_MLflow.md>) · [overview ↑](<_index.md>) · section 4/4 of [Fine-tune Hugging Face models for a single GPU](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to fine-tune a natural language processing model with Hugging Face Transformers on a single node GPU.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/fine-tune-model](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/huggingface/fine-tune-model); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes common CUDA errors and guidance on how to resolve them.

### OutOfMemoryError: CUDA out of memory

When training large models, a common error you may encounter is the CUDA out of memory error.

Example:

```console
OutOfMemoryError: CUDA out of memory. Tried to allocate 20.00 MiB (GPU 0; 14.76 GiB total capacity; 666.34 MiB already allocated; 17.75 MiB free; 720.00 MiB reserved in total by PyTorch) If reserved memory is >> allocated memory try setting max_split_size_mb to avoid fragmentation.  See documentation for Memory Management and PYTORCH_CUDA_ALLOC_CONF.
```

Try the following recommendations to resolve this error:

- Reduce the batch size for training. You can reduce the `per_device_train_batch_size` value in [TrainingArguments](https://huggingface.co/docs/transformers/main/en/main_classes/trainer#transformers.TrainingArguments).
- Use lower precision training. You can set `fp16=True` in [TrainingArguments](https://huggingface.co/docs/transformers/main/en/main_classes/trainer#transformers.TrainingArguments).
- Use gradient\_accumulation\_steps in [TrainingArguments](https://huggingface.co/docs/transformers/main/en/main_classes/trainer#transformers.TrainingArguments) to effectively increase overall batch size.
- Use [8-bit Adam optimizer](https://huggingface.co/docs/transformers/main/en/perf_train_gpu_one#8bit-adam).
- Clean up the GPU memory before training. Sometimes, GPU memory may be occupied by some unused code.

  ```python
  from numba import cuda
  device = cuda.get_current_device()
  device.reset()
  ```

### CUDA kernel errors

When running the training, you may get CUDA kernel errors.

Example:

```console
CUDA kernel errors might be asynchronously reported at some other API call, so the stacktrace below might be incorrect.

For debugging, consider passing CUDA_LAUNCH_BLOCKING=1.
```

To troubleshoot:

- Try running the code on CPU to see if the error is reproducible.
- Another option is to get a better traceback by setting `CUDA_LAUNCH_BLOCKING=1`:

  ```python
  import os
  os.environ["CUDA_LAUNCH_BLOCKING"] = "1"
  ```

## Notebook: Fine-tune text classification on a single GPU

To get started quickly with example code, this example notebook provides an end-to-end example for fine-tuning a model for text classification. The subsequent sections of this article go into more detail around using Hugging Face for fine-tuning on Azure Databricks.

#### Fine-tuning Hugging Face text classification models notebook

[Get notebook](https://docs.databricks.com/notebooks/source/deep-learning/tune-classification-model-hugging-face-transformers.html)

## Additional resources

Learn more about Hugging Face on Azure Databricks.

- [What are Hugging Face Transformers?](<../huggingface.md>)
- You can use Hugging Face Transformers models on Spark to scale out your NLP batch applications, see [Model inference using Hugging Face Transformers for NLP](https://learn.microsoft.com/en-us/azure/databricks/archive/machine-learning/train-model/model-inference-nlp).
