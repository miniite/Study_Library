---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_utils/03_Data_utility_dbutils_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Utilities ( dbutils ) reference - Data utility (dbutils.data)

[← Command help](<02_Command_help.md>) · [File system utility (dbutils.fs) →](<04_File_system_utility_dbutils_fs.md>) · section 3/9 of [Databricks Utilities ( dbutils ) reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Understand and learn how to use Databricks Utilities to work with files, object storage, and secrets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Note

Available in Databricks Runtime 9.0 and above.

The data utility module contains commands to understand and interact with datasets.

The following table lists the available commands for this utility, which you can retrieve using `dbutils.data.help()`.

| Command | Description |
| --- | --- |
| [summarize](#dbutils-data-summarize) | Summarize a Spark DataFrame and visualize the statistics to get quick insights |

### summarize command (dbutils.data.summarize)

Note

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

`summarize(df: Object, precise: boolean): void`

Calculates and displays summary statistics of an Apache Spark DataFrame or pandas DataFrame. This command is available for Python, Scala and R.

Important

This command analyzes the complete contents of the DataFrame. Running this command for very large DataFrames can be very expensive.

To display complete help for this command, run:

```
dbutils.data.help("summarize")
```

In Databricks Runtime 10.4 LTS and above, you can use the additional `precise` parameter to adjust the precision of the computed statistics.

- When `precise` is set to false (the default), some returned statistics include approximations to reduce run time.
  - The number of distinct values for categorical columns may have ~5% relative error for high-cardinality columns.
  - The frequent value counts may have an error of up to 0.01% when the number of distinct values is greater than 10000.
  - The histograms and percentile estimates may have an error of up to 0.01% relative to the total number of rows.
- When `precise` is set to true, the statistics are computed with higher precision. All statistics except for the histograms and percentiles for numeric columns are now exact.
  - The histograms and percentile estimates may have an error of up to 0.0001% relative to the total number of rows.

The tooltip at the top of the data summary output indicates the mode of the current run.

#### Example

This example displays summary statistics for an Apache Spark DataFrame with approximations enabled by default. To see the
results, run this command in a notebook. This example is based on [Sample datasets](<../../06_Data_guides/databricks_datasets.md>).

##### Python

```python
df = spark.read.format('csv').load(
  '/databricks-datasets/Rdatasets/data-001/csv/ggplot2/diamonds.csv',
  header=True,
  inferSchema=True
)
dbutils.data.summarize(df)
```

##### R

```r
df <- read.df("/databricks-datasets/Rdatasets/data-001/csv/ggplot2/diamonds.csv", source = "csv", header="true", inferSchema = "true")
dbutils.data.summarize(df)
```

##### Scala

```scala
val df = spark.read.format("csv")
  .option("inferSchema", "true")
  .option("header", "true")
  .load("/databricks-datasets/Rdatasets/data-001/csv/ggplot2/diamonds.csv")
dbutils.data.summarize(df)
```

The visualization uses [SI notation](https://en.wikipedia.org/wiki/International_System_of_Units#Prefixes) to concisely render numerical values smaller than 0.01 or larger than 10000. As an example, the numerical value `1.25e-15` will be rendered as `1.25f`. One exception: the visualization uses “`B`” for `1.0e9` ([giga](https://en.wikipedia.org/wiki/Giga-)) instead of “`G`”.
