---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/eda_tutorial/03_Understand_the_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: EDA techniques using Databricks notebooks - Understand the data

[← Download the dataset and import CSV file](<02_Download_the_dataset_and_import_CS.md>) · [Clean the data →](<04_Clean_the_data.md>) · section 3/7 of [Tutorial: EDA techniques using Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Conduct exploratory data analysis (EDA) in a Azure Databricks notebook with Python: load and clean data, explore with the output table, and visualize trends.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial](https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Understanding the basics of the dataset is crucial for any data science project. It involves familiarizing oneself with the structure, types, and quality of the data at hand.

In a Azure Databricks notebook, you can use the `display(df)` command to display the dataset.

![Cell output displaying the dataset as a table.](<../../_media/eda_display_df_3ab76f_67e901.png>)

Because the dataset has more than 10,000 rows, this command returns a truncated dataset. On the left of each column, you can see the column's data type. To learn more, see [Format columns](<../../20_Notebooks/notebook_outputs/01_Clear_notebook_state_and_outputs_R.md#format-columns>).

### Use pandas for data insights

To understand your dataset effectively, use the following pandas commands:

- The `df.shape` command returns the dimensions of the DataFrame, giving you a quick overview of the number of rows and columns.

  ![Cell output displaying df.shape.](<../../_media/eda_df_shape_7f571f_494a6a.png>)
- The `df.dtypes` command provides the data types of each column, helping you understand the kind of data you are dealing with. You can also see the data type for each column in the results table.

  ![Cell output displaying df.dtypes.](<../../_media/eda_df_dtypes_aadbe9_3d3cd2.png>)
- The `df.describe()` command generates descriptive statistics for numerical columns, such as mean, standard deviation, and percentiles, which can help you identify patterns, detect anomalies, and understand the distribution of your data. Use it with `display()` to see summary statistics in a tabular format you can interact with. See [Explore the data using the Databricks notebook output table](#table).

  ![Cell output displaying df.describe.](<../../_media/eda_df_describe_0d39e0_04c1ef.png>)

### Generate a data profile

Note

Available in Databricks Runtime 9.1 LTS and above.

Azure Databricks notebooks include built-in data profiling capabilities. When viewing a DataFrame with the Azure Databricks display function, you can generate a data profile from the table output.

```python
# Display the DataFrame, then click "+ > Data Profile" to generate a data profile
display(df)
```

![Click to generate a data profile from the table output.](<../../_media/eda_add_data_profile_c82204_aeb427.png>)

Click **+** > **Data Profile** next to the **Table** in the output. This runs a new command that generates a profile of the data in the DataFrame.

![The generated data profile from the table output.](<../../_media/eda_data_profile_f378f0_60b672.png>)

The data profile includes summary statistics for numeric, string, and date columns as well as histograms of the value distributions for each column. You can also generate data profiles programmatically; see [summarize command (dbutils.data.summarize)](<../../23_Developers/databricks_utils/03_Data_utility_dbutils_data.md#summarize-command-dbutilsdatasummarize>).
