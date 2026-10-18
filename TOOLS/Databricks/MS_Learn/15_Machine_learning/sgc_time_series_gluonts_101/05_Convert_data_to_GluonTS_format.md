---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_time_series_gluonts_101/05_Convert_data_to_GluonTS_format"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Forecasting time series with GluonTS - Convert data to GluonTS format

[← Configure prediction parameters](<04_Configure_prediction_parameters.md>) · [Create train/test split for backtesting →](<06_Create_train_test_split_for_backte.md>) · section 5/8 of [Forecasting time series with GluonTS](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Forecast probabilistic time series on AI Runtime (serverless GPU) with GluonTS deep learning models, including evaluation metrics and checkpoint management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Convert the Pandas DataFrame to GluonTS format and visualize the time series. See the GluonTS [Quick start](https://ts.gluon.ai/stable/tutorials/forecasting/quick_start_tutorial.html) for more examples.

```python
# convert to GluonTS format, taking only the data between start_training_date and end_dataset_date
ts_dataset = PandasDataset(
    dict(ts_sample[(ts_sample.index > start_training_date) & (ts_sample.index <= end_dataset_date)].astype(np.float32))
)

# visualize time series in the GluonTS dataset
for i, entry in enumerate(islice(ts_dataset, MAX_TS_TO_DISPLAY)):
    to_pandas(entry).plot(label=entry[FieldName.ITEM_ID], color=colors[i % len(colors)])
    plt.legend()
    plt.tight_layout()
    plt.show()

print(f'The GluonTS dataset contains {len(ts_dataset)} individual time series from {start_training_date} to {end_dataset_date}')
```
