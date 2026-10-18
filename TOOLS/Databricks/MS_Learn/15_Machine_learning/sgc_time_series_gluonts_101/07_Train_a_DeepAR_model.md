---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_time_series_gluonts_101/07_Train_a_DeepAR_model"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Forecasting time series with GluonTS - Train a DeepAR model

[← Create train/test split for backtesting](<06_Create_train_test_split_for_backte.md>) · [Resume training from checkpoint →](<08_Resume_training_from_checkpoint.md>) · section 7/8 of [Forecasting time series with GluonTS](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Forecast probabilistic time series on AI Runtime (serverless GPU) with GluonTS deep learning models, including evaluation metrics and checkpoint management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Train a DeepAR estimator, a recurrent neural network model for probabilistic forecasting. See [Available Models](https://ts.gluon.ai/stable/getting_started/models.html) in the GluonTS documentation for other algorithms.

Configure the DeepAR model hyperparameters and training settings. The model uses a context length of 4 times the prediction length and saves checkpoints after each epoch.

```python
NUM_EPOCHS = 10

os.makedirs(CHECKPOINT_PATH, exist_ok=True)

checkpoint_cb = ModelCheckpoint(
    dirpath=CHECKPOINT_PATH,
    filename="deepar-{epoch:02d}-{step}",
    save_top_k=-1,           # keep all checkpoints
    every_n_epochs=1,        # save after every epoch
    save_on_train_epoch_end=True,
)

# set required model hyperparameters. See GluonTS repository for the full list of hyperparameters
model_hyperparameters = {
    "freq":freq,
    "prediction_length":prediction_length,
    "context_length":4*prediction_length,
}

# set required trainer hyperparameters
trainer_hyperparameters = {
    "accelerator":"auto",
    "max_epochs":NUM_EPOCHS,
    "callbacks":[checkpoint_cb]
}

# create a DeepAR estimator
deepar_estimator = DeepAREstimator(
  **model_hyperparameters,
  trainer_kwargs=trainer_hyperparameters,
)
```

Train the DeepAR model on the training dataset. Training for 10 epochs takes approximately 60 seconds on a single GPU.

```python
# Suppress known compatibility warnings
import warnings
warnings.filterwarnings("ignore", message="Using a non-tuple sequence for multidimensional indexing")

torch.set_float32_matmul_precision('high')
```

```python
# train the network
# the training for 10 epochs takes about 60 second on a single GPU in this notebook
deepar_predictor = deepar_estimator.train(train_ds)
```

## Generate and visualize predictions

Use the trained model to predict the next 7 days for each time series. The visualizations show predicted values with 90% confidence intervals and ground truth values.

```python
# predict
forecasts = deepar_predictor.predict(test_pairs.input, num_samples=20)

# ground truth
labels = [to_pandas(l) for l in test_pairs.label]

# visualize predictions
for i, forecast in enumerate(islice(forecasts, MAX_TS_TO_DISPLAY)):
    plt.plot(labels[i][-NUM_WINDOWS*prediction_length:].to_timestamp())
    forecast.plot(intervals=(0.9,), show_label=True)
    plt.legend([f"Ground truth: {forecast.item_id}", "predicted median", "90% confidence interval"])
    plt.show()
```

## Evaluate model performance

Calculate evaluation metrics using the GluonTS [Evaluator](https://ts.gluon.ai/stable/tutorials/forecasting/quick_start_tutorial.html#Visualize-and-evaluate-forecasts). Metrics include MASE, RMSE, and quantile losses.

```python
# calculate evaluation metrics
evaluator = Evaluator(quantiles=[0.1, 0.5, 0.9])
agg_metrics, item_metrics = evaluator(
    labels,
    deepar_predictor.predict(test_pairs.input, num_samples=20),
    num_series=len(test_pairs),
)

# metrics per time series
item_metrics.display()

# aggregated metrics
print(json.dumps(agg_metrics, indent=2))
```
