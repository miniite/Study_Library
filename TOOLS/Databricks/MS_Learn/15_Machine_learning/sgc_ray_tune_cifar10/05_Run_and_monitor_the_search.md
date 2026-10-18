---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_ray_tune_cifar10/05_Run_and_monitor_the_search"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-ray-tune-cifar10"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tune a CIFAR-10 model with Ray Tune - Run and monitor the search

[← Define the Ray Tune training function](<04_Define_the_Ray_Tune_training_funct.md>) · [Evaluate the best checkpoint →](<06_Evaluate_the_best_checkpoint.md>) · section 5/6 of [Tune a CIFAR-10 model with Ray Tune](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Tune a PyTorch image classifier on CIFAR-10 with Ray Tune, concurrent GPU trials, and early stopping.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-ray-tune-cifar10](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-ray-tune-cifar10); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you run the next cell, open the dashboard link printed by `ray_init()`. On the **Jobs** page, open the running job to inspect the trial actors, task logs, and GPU reservations. With a 0.5 GPU reservation per trial, Ray can run two trials at the same time on 1xA10 compute.

```python
tuner = tune.Tuner(
    trainable,
    param_space=search_space,
    tune_config=tune.TuneConfig(
        metric="loss",
        mode="min",
        scheduler=asha_scheduler,
        num_samples=NUM_SAMPLES,
        max_concurrent_trials=2,
    ),
    run_config=tune.RunConfig(
        name=f"cifar10-{uuid.uuid4().hex[:8]}",
        storage_path=str(RESULTS_DIR),
        checkpoint_config=tune.CheckpointConfig(
            num_to_keep=1,
            checkpoint_score_attribute="loss",
            checkpoint_score_order="min",
        ),
    ),
)
results = tuner.fit()

if results.num_errors:
    trial_errors = "\n\n".join(str(error) for error in results.errors)
    raise RuntimeError(
        f"{results.num_errors} of {len(results)} trials failed:\n{trial_errors}"
    )
```

## Inspect the best trial

Select the trial with the lowest reported validation loss and inspect its hyperparameters and final metrics.

```python
best_result = results.get_best_result(metric="loss", mode="min")

print("Best hyperparameters:", best_result.config)
print(f"Validation loss: {best_result.metrics['loss']:.4f}")
print(f"Validation accuracy: {best_result.metrics['accuracy']:.2%}")

results_dataframe = results.get_dataframe()
display(
    results_dataframe[
        [
            "loss",
            "accuracy",
            "config/first_hidden_size",
            "config/second_hidden_size",
            "config/learning_rate",
            "config/batch_size",
        ]
    ].sort_values("loss")
)
```
