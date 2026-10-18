---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_time_series_gluonts_101/03_Load_electricity_consumption_datas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Forecasting time series with GluonTS - Load electricity consumption dataset

[← Import required libraries](<02_Import_required_libraries.md>) · [Configure prediction parameters →](<04_Configure_prediction_parameters.md>) · section 3/8 of [Forecasting time series with GluonTS](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Forecast probabilistic time series on AI Runtime (serverless GPU) with GluonTS deep learning models, including evaluation metrics and checkpoint management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This notebook uses the electricity consumption [dataset](https://archive.ics.uci.edu/dataset/321/electricityloaddiagrams20112014) from the University of California, Irvine repository. The dataset contains electricity consumption readings from 370 clients between 2011-2014, with values recorded every 15 minutes in kW.

Configure the dataset source URL and file name for downloading.

```python
data_file_name = 'LD2011_2014.txt'
dataset_url = 'https://archive.ics.uci.edu/static/public/321/electricityloaddiagrams20112014.zip'
```

The dataset file is approximately 800 MB when extracted, which exceeds the 500 MB workspace file limit for Databricks serverless notebooks. The following code uses a temporary directory to download and extract the data, then loads it into a Pandas DataFrame.

```python
# download and extract data
# the electricity dataset https://archive.ics.uci.edu/ml/datasets/ElectricityLoadDiagrams20112014 from the repository of the University of California, Irvine

with tempfile.TemporaryDirectory() as tmp_dir_name:
  temp_zip = f'{tmp_dir_name}/ts.zip'
  print(f'Downloading data zip file from: {dataset_url}')
  wget.download(dataset_url, out=temp_zip)

  with zipfile.ZipFile(temp_zip, 'r') as zip_ref:
    print(f'Extracting data to: {tmp_dir_name}')
    data_file_path = zip_ref.extract(data_file_name, tmp_dir_name)
    print(f'Zip extracted to: {data_file_path}')

  print('Loading data into Pandas DataFrame')
  df_raw = pd.read_csv(
    data_file_path,
    sep=';',
    index_col=0,
    decimal=',',
    parse_dates=True,
  )
```

Preview the raw electricity consumption data with 15-minute intervals.

## Resample data to hourly intervals

Resample the data from 15-minute to 1-hour intervals to reduce the number of data points and speed up training.

```python
# see the data
df_raw
```

```python
# resample to 1h intervals to reduce the number of data points
freq = "1h"
div = 4 # 1 hour contain 4x 15 min intervals, you need to  delete the resampled value by 4
data_kw = df_raw.resample(freq).sum() / div

data_kw
```
