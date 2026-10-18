---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/eda_tutorial/04_Clean_the_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: EDA techniques using Databricks notebooks - Clean the data

[← Understand the data](<03_Understand_the_data.md>) · [Explore the data using the Databricks notebook output table →](<05_Explore_the_data_using_the_Databri.md>) · section 4/7 of [Tutorial: EDA techniques using Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Conduct exploratory data analysis (EDA) in a Azure Databricks notebook with Python: load and clean data, explore with the output table, and visualize trends.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial](https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Cleaning data is a vital step in EDA to ensure the dataset is accurate, consistent, and ready for meaningful analysis. This process involves several key tasks to ensure the data is ready for analysis, including:

- Identifying and removing any duplicate data.
- Handling missing values, which might involve replacing them with a specific value or removing the affected rows.
- Standardizing data types (for example, converting strings to `datetime`) through conversions and transformations to ensure consistency. You might also want to convert data to a format that's easier for you to work with.

This cleaning phase is essential as it improves the quality and reliability of the data, enabling more accurate and insightful analysis.

### Tip: Use Genie Code to help with data cleaning tasks

You can use Genie Code to help you generate code. Create a new code cell and click the **generate** link or use the Genie Code icon in the top right to open Genie Code. Enter a query for Genie Code. Genie Code may either generate Python or SQL code or generate a text description. For different results, click **Regenerate**.

For example, try the following prompts to use Genie Code to help you clean the data:

- Check if `df` contains any duplicate columns or rows. Print the duplicates. Then, delete the duplicates.
- What format are date columns in? Change it to `'YYYY-MM-DD'`.
- I'm not going to use the `XXX` column. Delete it.

See [Get coding help from Genie Code](<../../11_Genie/code_assistant/_index.md>).

### Remove duplicate data

Check if the data has any duplicate rows or columns. If so, remove them.

Tip

**Use Genie Code to generate code for you.**

Try entering the prompt: “Check if df contains any duplicate columns or rows. Print the duplicates. Then, delete the duplicates.” Genie Code might generate code like the sample below.

```python
# Check for duplicate rows
duplicate_rows = df.duplicated().sum()

# Check for duplicate columns
duplicate_columns = df.columns[df.columns.duplicated()].tolist()

# Print the duplicates
print("Duplicate rows count:", duplicate_rows)
print("Duplicate columns:", duplicate_columns)

# Drop duplicate rows
df = df.drop_duplicates()

# Drop duplicate columns
df = df.loc[:, ~df.columns.duplicated()]
```

In this case, the dataset does not have any duplicate data.

### Handle null or missing values

A common way to treat NaN or Null values is to replace them with 0 for easier mathematical processing.

```python
df = df.fillna(0) # Replace all NaN (Not a Number) values with 0
```

This ensures that any missing data in the DataFrame is replaced with 0, which can be useful for subsequent data analysis or processing steps where missing values might cause issues.

### Reformat dates

Dates are often formatted in various ways in different datasets. They might be in date format, strings, or integers.

For this analysis, treat the `year` column as an integer. The following code is one way to do this:

```python
# Ensure the 'year' column is converted to the correct data type (integer for year)
df['year'] = pd.to_datetime(df['year'], format='%Y', errors='coerce').dt.year

# Confirm the changes
df.year.dtype
```

This ensures that the `year` column contains only integer year values, with any invalid entries converted to `NaT` (Not a Time).
