---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_finetune_qwen3_4b/05_Register_model_in_Unity_Catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3-4b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Full fine-tuning of Qwen3-4B - Register model in Unity Catalog

[← Train the model](<04_Train_the_model.md>) · [overview ↑](<_index.md>) · section 5/5 of [Full fine-tuning of Qwen3-4B](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Full-weight fine-tune the Qwen3-4B large language model on a single H100 GPU with AI Runtime (serverless GPU) for maximum model customization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3-4b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3-4b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The next cell registers the fine-tuned model in Unity Catalog for governance and deployment:

### Model registration workflow

1. **Load trained model**: Loads the saved full-weight model and tokenizer
2. **Prepare for logging**: Creates a transformers model dictionary with the model and tokenizer
3. **Register in Unity Catalog**: Logs to MLflow and registers in Unity Catalog
4. **Add metadata**: Includes task type, model family, and size information

### Benefits of Unity Catalog registration

- **Governance**: Centralized model registry with access control and lineage tracking
- **Versioning**: Automatic version management for model lifecycle
- **Deployment**: Easy deployment to model serving endpoints
- **Discoverability**: Models are searchable and documented in Unity Catalog

```python
mlflow_run_id = mlflow.last_active_run().info.run_id
print("\nRegistering model with MLflow and Unity Catalog...")

with mlflow.start_run(run_id=mlflow_run_id):
    try:
        # Load the trained full-weight model for registration
        print("Loading fine-tuned model for registration...")
        trained_model = AutoModelForCausalLM.from_pretrained(
            training_args.output_dir,
            torch_dtype=torch.bfloat16,
            trust_remote_code=True
        )
        tokenizer = AutoTokenizer.from_pretrained(training_args.output_dir)
        model_type = "Full fine-tuning"
        size_params = "4b"

        # Prepare transformers model dictionary
        transformers_model = {
            "model": trained_model,
            "tokenizer": tokenizer
        }

        # Create Unity Catalog model name
        full_model_name = f"{UC_CATALOG}.{UC_SCHEMA}.{UC_MODEL_NAME}"

        print(f"Registering model as: {full_model_name}")

        # Start MLflow run and log model
        task = "llm/v1/chat"
        model_info = mlflow.transformers.log_model(
            transformers_model=transformers_model,
            task=task,
            registered_model_name=full_model_name,
            metadata={
                "task": task,
                "pretrained_model_name": MODEL_NAME,
                "databricks_model_family": "Qwen3ForCausalLM",
                "databricks_model_size_parameters": size_params,
            },
            repo_type="local",  # Fix: specify repo_type for local path
        )

        print(f"✓ Model successfully registered in Unity Catalog: {full_model_name}")
        print(f"✓ MLflow model URI: {model_info.model_uri}")

        # Print deployment information
        print(f"\n📦 Model Registration Complete!")
        print(f"Unity Catalog Path: {full_model_name}")
        print(f"Model Type: {model_type}")

    except Exception as e:
        print(f"✗ Model registration failed: {e}")
        print("Model is still saved locally and can be registered manually")
        print(f"Local model path: {training_args.output_dir}")
        raise
```

## Next steps

Your Qwen3-4B model has been successfully fine-tuned with full-weight fine-tuning and registered in Unity Catalog. Next, you can:

- **Deploy the model**: [Serve models with Model Serving](<../model_serving/_index.md>)
- **Learn more about distributed training**: [Multi-GPU and multi-node distributed training](<../gpu_distributed_training.md>)
- **Track experiments and monitor GPUs**: [Experiment tracking and observability](<../tracking_observability/_index.md>)
- **Troubleshoot issues**: [Troubleshoot issues on serverless GPU compute](<../guides.md>)

## Example notebook

#### Full fine-tuning of Qwen3-4B

[Get notebook](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-finetune-qwen3-4b.html)
