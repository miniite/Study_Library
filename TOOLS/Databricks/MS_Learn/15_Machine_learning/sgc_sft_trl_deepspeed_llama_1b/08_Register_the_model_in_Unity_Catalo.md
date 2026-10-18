---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_sft_trl_deepspeed_llama_1b/08_Register_the_model_in_Unity_Catalo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fine-tune Llama 3.2 1B using AI Runtime - Register the model in Unity Catalog

[← Save the fine-tuned model and test inference](<07_Save_the_fine_tuned_model_and_test.md>) · [overview ↑](<_index.md>) · section 8/8 of [Fine-tune Llama 3.2 1B using AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Fully fine-tune Llama 3.2 1B with supervised fine-tuning and DeepSpeed ZeRO Stage 3 on 8 H100 GPUs on AI Runtime (serverless GPU).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Log the fine-tuned model to MLflow and register it in Unity Catalog for deployment and serving. The model is logged with:

- **Model and tokenizer**: Both components needed for inference
- **Task type**: Configured as `llm/v1/chat` for conversational AI
- **Input example**: Sample chat message format for testing
- **Unity Catalog registration**: Automatically registers the model in the configured catalog and schema

Once registered, the model can be deployed to model serving endpoints or used for batch inference.

```python
run_id = results[0].get('mlflow_run_id')
mlflow.set_registry_uri("databricks-uc")

# log the model to mlflow using the latest run id and register to Unity Catalog
with mlflow.start_run(run_id=run_id) as run:
    components = {
        "model": model,
        "tokenizer": tokenizer
    }
    logged_model = mlflow.transformers.log_model(
        transformers_model=components,
        name="model",
        task="llm/v1/chat",
        input_example={
            "messages": [
                {"role": "user", "content": "What is machine learning?"}
            ]
        },
        registered_model_name=REGISTERED_MODEL_NAME
        )
    print(f"🔍 Model logged to: {logged_model}")
```

## Next steps

- [AI Runtime](<../ai_runtime.md>)
- [Best practices for AI Runtime](<../tracking_observability/_index.md>)
- [Troubleshoot issues on AI Runtime](<../guides.md>)
- [Multi-GPU and multi-node distributed training](<../gpu_distributed_training.md>)
- [Train models with MLflow](<../models/_index.md>)
- [Deploy models with Model Serving](<../model_serving/_index.md>)

## Example notebook

#### Fine-tune Llama 3.2 1B using AI Runtime

[Get notebook](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-sft-trl-deepspeed-llama-1b.html)
