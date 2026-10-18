---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_time_series_gluonts_101/08_Resume_training_from_checkpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Forecasting time series with GluonTS - Resume training from checkpoint

[← Train a DeepAR model](<07_Train_a_DeepAR_model.md>) · [overview ↑](<_index.md>) · section 8/8 of [Forecasting time series with GluonTS](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Forecast probabilistic time series on AI Runtime (serverless GPU) with GluonTS deep learning models, including evaluation metrics and checkpoint management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Load a saved checkpoint and continue training for additional epochs. This demonstrates how to resume training from a previously saved model state.

Configure the model to train for an additional 10 epochs starting from the saved checkpoint at epoch 9.

```python
# set required model hyperparameters. See GluonTS repository for the full list of hyperparameters
model_hyperparameters = {
    "freq": freq,
    "prediction_length": prediction_length,
    "context_length": 4 * prediction_length,
}

# set required trainer hyperparameters
trainer_hyperparameters = {
    "accelerator": "auto",
    "max_epochs": NUM_EPOCHS + 10, # Train for another 10 epochs
    "callbacks": [checkpoint_cb],
}

# create a DeepAR estimator using the model checkpoint
deepar_estimator = DeepAREstimator(
    **model_hyperparameters,
    trainer_kwargs=trainer_hyperparameters,
)

updated_predictor = deepar_estimator.train(
    training_data=train_ds,
    ckpt_path=f"{CHECKPOINT_PATH}/deepar-epoch=09-step=500.ckpt",
)
```

## Next steps

This notebook demonstrated the basics of time series forecasting with GluonTS on Databricks serverless GPU compute. To learn more:

- [GluonTS extended tutorial](https://ts.gluon.ai/stable/tutorials/forecasting/extended_tutorial.html) - Advanced forecasting examples
- [GluonTS available models](https://ts.gluon.ai/stable/getting_started/models.html) - Complete list of pre-built models
- [Databricks serverless GPU compute best practices](<../tracking_observability/_index.md>) - Optimization tips
- [Troubleshoot serverless GPU compute](<../guides.md>) - Common issues and solutions

## Example notebook

#### Forecasting time series with GluonTS

[Get notebook](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-time-series-gluonts-101.html)
