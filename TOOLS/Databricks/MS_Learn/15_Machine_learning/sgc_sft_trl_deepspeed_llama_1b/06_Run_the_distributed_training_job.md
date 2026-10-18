---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_sft_trl_deepspeed_llama_1b/06_Run_the_distributed_training_job"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fine-tune Llama 3.2 1B using AI Runtime - Run the distributed training job

[← Define the distributed training function](<05_Define_the_distributed_training_fu.md>) · [Save the fine-tuned model and test inference →](<07_Save_the_fine_tuned_model_and_test.md>) · section 6/8 of [Fine-tune Llama 3.2 1B using AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Fully fine-tune Llama 3.2 1B with supervised fine-tuning and DeepSpeed ZeRO Stage 3 on 8 H100 GPUs on AI Runtime (serverless GPU).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Run the training function by calling `.distributed()` on the decorated function. This provisions the AI Runtime resources, runs the training across 8 H100 GPUs with DeepSpeed optimization, and returns the results.

The training process:

- Provisions 8 H100 GPUs automatically
- Downloads the model and dataset from HuggingFace
- Trains the model with full fine-tuning
- Saves checkpoints to the Unity Catalog volume
- Logs metrics to MLflow
- Returns training status, final loss, and MLflow run ID

```python
# Execute the distributed training
results = run_distributed_trl_sft.distributed()

print("🏁 Training execution completed!")
print(f"📊 Results: {results}")

if results and results[0].get('status') == 'success':
    print("✅ Training completed successfully!")
    print(f"💾 Model saved to: {results[0].get('output_dir', 'N/A')}")
    print(f"📈 Final loss: {results[0].get('final_loss', 'N/A')}")
    print(f"🎉 MLflow run ID: {results[0].get('mlflow_run_id', 'N/A')}")
else:
    print("❌ Training failed!")
    if results and 'error' in results:
        print(f"🔍 Error: {results['error']}")
```
