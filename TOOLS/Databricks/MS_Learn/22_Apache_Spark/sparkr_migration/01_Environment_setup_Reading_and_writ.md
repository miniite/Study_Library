---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/sparkr_migration/01_Environment_setup_Reading_and_writ"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/sparkr-migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate from SparkR to sparklyr - Environment setup + Reading and writing data

[← overview](<_index.md>) · [Processing data →](<02_Processing_data.md>) · section 1/5 of [Migrate from SparkR to sparklyr](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Migrate from SparkR to sparklyr in Azure Databricks following SparkR deprecation in Spark 4.0, with function mappings and code examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/sparkr-migration](https://learn.microsoft.com/en-us/azure/databricks/sparkr/sparkr-migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Environment setup

### Installation

If you are in the Azure Databricks workspace, no installation is required. Load sparklyr with `library(sparklyr)`. To install sparklyr locally outside of Azure Databricks, see [Get Started](https://spark.posit.co/get-started/).

### Connecting to Spark

Connect to Spark with sparklyr in the Databricks workspace or locally using [Databricks Connect](<../../23_Developers/databricks_connect_fba110.md>):

**Workspace**:

```r
library(sparklyr)
sc <- spark_connect(method = "databricks")
```

**Databricks Connect**:

```r
sc <- spark_connect(method = "databricks_connect")
```

For more details and an extended tutorial on Databricks Connect with sparklyr, see [Getting Started](https://spark.posit.co/deployment/databricks-connect.html).

sparklyr has a family of `spark_read_*()` and `spark_write_*()` functions to load and save data, unlike SparkR's generic `read.df()` and `write.df()` functions. There are also unique functions to create Spark DataFrames or Spark SQL temporary views from R data frames in memory.

| Task | SparkR | sparklyr |
| --- | --- | --- |
| Copy data to Spark | `createDataFrame()` | `copy_to()` |
| Create temporary view | `createOrReplaceTempView()` | Use `invoke()` with method directly |
| Write data to table | `saveAsTable()` | `spark_write_table()` |
| Write data to a specified format | `write.df()` | `spark_write_<format>()` |
| Read data from table | `tableToDF()` | `tbl()` or `spark_read_table()` |
| Read data from a specified format | `read.df()` | `spark_read_<format>()` |

### Loading data

To convert an R data frame to a Spark DataFrame, or to create a temporary view out of a DataFrame to apply SQL to it:

#### SparkR

```r
mtcars_df <- createDataFrame(mtcars)
```

#### sparklyr

```r
mtcars_tbl <- copy_to(
  sc,
  df = mtcars,
  name = "mtcars_tmp",
  overwrite = TRUE,
  memory = FALSE
)
```

`copy_to()` creates a temporary view using the specified name. You can use name to reference data if you are using SQL directly (for example, `sdf_sql()`). Also, `copy_to()` caches data by setting the `memory` parameter to `TRUE`.

### Creating views

The following code examples show how temporary views are created:

#### SparkR

```r
createOrReplaceTempView(mtcars_df, "mtcars_tmp_view")
```

#### sparklyr

```r
spark_dataframe(mtcars_tbl) |>
  invoke("createOrReplaceTempView", "mtcars_tmp_view")
```

### Writing data

The following code examples show how data is written:

#### SparkR

```r
# Save a DataFrame to Unity Catalog
saveAsTable(
  mtcars_df,
  tableName = "<catalog>.<schema>.<table>",
  mode = "overwrite"
)

# Save a DataFrame to local filesystem using Delta format
write.df(
  mtcars_df,
  path = "file:/<path/to/save/delta/mtcars>",
  source = "delta",
  mode = "overwrite"
)
```

#### sparklyr

```r
# Save tbl_spark to Unity Catalog
spark_write_table(
  mtcars_tbl,
  name = "<catalog>.<schema>.<table>",
  mode = "overwrite"
)

# Save tbl_spark to local filesystem using Delta format
spark_write_delta(
  mtcars_tbl,
  path = "file:/<path/to/save/delta/mtcars>",
  mode = "overwrite"
)

# Use DBI
library(DBI)
dbWriteTable(
  sc,
  value = mtcars_tbl,
  name = "<catalog>.<schema>.<table>",
  overwrite = TRUE
)
```

### Reading data

The following code examples show how data is read:

#### SparkR

```r
# Load a Unity Catalog table as a DataFrame
tableToDF("<catalog>.<schema>.<table>")

# Load csv file into a DataFrame
read.df(
  path = "file:/<path/to/read/csv/data.csv>",
  source = "csv",
  header = TRUE,
  inferSchema = TRUE
)

# Load Delta from local filesystem as a DataFrame
read.df(
  path = "file:/<path/to/read/delta/mtcars>",
  source = "delta"
)

# Load data from a table using SQL - Databricks recommendeds using `tableToDF`
sql("SELECT * FROM <catalog>.<schema>.<table>")
```

#### sparklyr

```r
# Load table from Unity Catalog with dplyr
tbl(sc, "<catalog>.<schema>.<table>")

# or using `in_catalog`
tbl(sc, in_catalog("<catalog>", "<schema>", "<table>"))

# Load csv from local filesystem as tbl_spark
spark_read_csv(
  sc,
  name = "mtcars_csv",
  path = "file:/<path/to/csv/mtcars>",
  header = TRUE,
  infer_schema = TRUE
)

# Load delta from local filesystem as tbl_spark
spark_read_delta(
  sc,
  name = "mtcars_delta",
  path = "file:/tmp/test/sparklyr1"
)

# Load data using SQL
sdf_sql(sc, "SELECT * FROM <catalog>.<schema>.<table>")
```
