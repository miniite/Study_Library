---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/eda_tutorial/02_Download_the_dataset_and_import_CS"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: EDA techniques using Databricks notebooks - Download the dataset and import CSV file

[← What is EDA?](<01_What_is_EDA.md>) · [Understand the data →](<03_Understand_the_data.md>) · section 2/7 of [Tutorial: EDA techniques using Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Conduct exploratory data analysis (EDA) in a Azure Databricks notebook with Python: load and clean data, explore with the output table, and visualize trends.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial](https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial demonstrates EDA techniques by examining global energy and emissions data. To follow along, download the [Energy Consumption Dataset by Our World in Data](https://www.kaggle.com/datasets/whisperingkahuna/energy-consumption-dataset-by-our-world-in-data/code) from Kaggle. This tutorial uses the `owid-energy-data.csv` file.

To import the dataset to your Azure Databricks workspace:

1. In the sidebar of the workspace, click **Workspace** to navigate to the workspace browser.
2. Drag and drop the CSV file, `owid-energy-data.csv`, into your workspace.

   This opens the **Import** modal. Note the **Target folder** listed here. This is set to your current folder in the workspace browser and becomes the imported file's destination.
3. Click **Import**. The file should appear in the target folder in your workspace.
4. You need the file path to load the file into your notebook later. Find the file in your workspace browser. To copy the file path to your clipboard, right-click on the file name, then select **Copy URL/path** > **Full path**.

## Create a new notebook

To create a new notebook in your user home folder, click ![New Icon](<../../_media/create_icon_9d8a03_afdd6c.png>) **New** in the sidebar and select **Notebook** from the menu.

At the top, next to the notebook's name, select **Python** as the default language for the notebook.

To learn more about creating and managing notebooks, see [Manage notebooks](<../../20_Notebooks/notebooks_manage.md>).

Add each of the code samples in this article to a new cell in your notebook. Or, use the [example notebook](#example-notebook) provided to follow along with the tutorial.

## Load CSV file

In a new notebook cell, load the CSV file. To do this, import `numpy` and `pandas`. These are useful Python libraries for data science and analysis.

Create a pandas DataFrame from the dataset for easier processing and visualization. Replace the file path below with the one you copied earlier.

```python
import numpy as np
import pandas as pd # Data processing, CSV file I/O (e.g. pd.read_csv)
df=pd.read_csv('/Workspace/Users/demo@databricks.com/owid-energy-data.csv') # Replace the file path here with the workspace path you copied earlier
```

Run the cell. The output should return the pandas DataFrame, including a list of each column and its type.

![Cell output of the imported DataFrame.](<../../_media/eda_dataframe_b533a7_f4a398.png>)
