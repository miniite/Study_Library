---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_finetune_llama_unsloth/05_Merge_LoRA_adapters_and_register_i"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Finetune Llama-3.2-3B with Unsloth - Merge LoRA adapters and register in Unity Catalog

[← Configure the supervised fine-tuning trainer](<04_Configure_the_supervised_fine_tuni.md>) · [overview ↑](<_index.md>) · section 5/5 of [Finetune Llama-3.2-3B with Unsloth](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Fine-tune Llama-3.2-3B with the Unsloth library and LoRA for parameter-efficient training on a single GPU on AI Runtime (serverless GPU).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Combine the trained LoRA adapter weights with the base model to create a single, deployable model. The merged model is then logged to MLflow and registered in Unity Catalog with the chat task type, making it ready for deployment to model serving endpoints.

```python
mlflow_run_id = mlflow.last_active_run().info.run_id
merged_model = model.merge_and_unload()
# Create Unity Catalog model name
full_model_name = f"{UC_CATALOG}.{UC_SCHEMA}.{UC_MODEL_NAME}"

try:
    with mlflow.start_run(run_id = mlflow_run_id):
        model_info = mlflow.transformers.log_model(
            transformers_model={'model': merged_model, 'tokenizer': tokenizer},
            name='model',
            registered_model_name=full_model_name, # TODO: Replace with your own model name!
            await_registration_for=3600,
            task='llm/v1/chat',
        )
    print(f"✓ Model successfully registered in Unity Catalog: {full_model_name}")
    print(f"✓ MLflow model URI: {model_info.model_uri}")
    print(f"✓ Model version: {model_info.version}")
except Exception as e:
    print(f"✗ Model registration failed: {e}")
    print("Model is still saved locally and can be registered manually")
    print(f"Local model path: {OUTPUT_DIR}")
```

## Next steps

The fine-tuned model is now registered in Unity Catalog and ready to serve. Learn more about deploying and using the model:

- [Deploy models for batch or real-time inference](<../model_serving/_index.md>)
- [Create and manage model serving endpoints](<../create_manage_serving_endpoints/_index.md>)
- [Unsloth documentation](https://docs.unsloth.ai/)

## Example notebook

#### Finetune Llama-3.2-3B with Unsloth

[Get notebook](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-finetune-llama-unsloth.html)
