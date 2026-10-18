---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_outputs/02_Download_results"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-outputs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook outputs and results - Download results

[← Clear notebook state and outputs + Results table](<01_Clear_notebook_state_and_outputs_R.md>) · [overview ↑](<_index.md>) · section 2/2 of [Notebook outputs and results](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Manage cell outputs in Databricks notebooks: work with results tables, sort and filter data, explore and format columns, and download results as CSV or Excel.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-outputs](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-outputs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, downloading results is enabled. To change this setting, see [Manage the ability to download results from notebooks](<../../25_Administration/notebooks.md#manage-download-results>).

You can download a cell result that contains tabular output to your local machine. Click the downward pointing arrow next to the tab title. The menu options depend on the number of rows in the result and the Databricks Runtime version. Downloaded results are saved on your local machine as a CSV file with a name corresponding to your notebook name.

![Download cell results.](<../../_media/download_result_9accba_9809fb.png>)

For notebooks connected to SQL warehouses or serverless compute, you can also download the results as an Excel file.

![Download all rows to an Excel file.](<../../_media/download_all_rows_excel_fbdff3_539a01.png>)

## Explore SQL cell results

In a Databricks notebook, results from a SQL language cell are automatically available as a DataFrame assigned to the variable `_sqldf`. On supported compute, you can give the result a custom name from the result banner or with `%sql --name <identifier>`, then use it in subsequent Python and SQL cells. See [Name SQL cell results](<../notebooks_code/02_Code_languages_in_notebooks.md#name-sql-cell-results>).

## View multiple outputs per cell

Python notebooks and `%python` cells in non-Python notebooks support multiple outputs per cell. For example, the output of the following code includes both the plot and the table:

```python
import pandas as pd
from sklearn.datasets import load_iris

data = load_iris()
iris = pd.DataFrame(data=data.data, columns=data.feature_names)
ax = iris.plot()
print("plot")
display(ax)
print("data")
display(iris)
```

## Resize outputs

Resize cell outputs by dragging the bottom right corner of the table or visualization.



## Commit notebook outputs in Databricks Git folders

To learn about committing .ipynb notebook outputs, see [Allow committing .ipynb notebook output](<../notebook_format.md#ipynb-repos>).

- The notebook must be a .ipynb file
- Workspace admin settings must allow notebook outputs to be committed
