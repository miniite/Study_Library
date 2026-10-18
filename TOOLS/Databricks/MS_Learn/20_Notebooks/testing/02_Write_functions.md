---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/testing/02_Write_functions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/testing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unit testing for Databricks notebooks - Write functions

[← Organize functions and unit tests](<01_Organize_functions_and_unit_tests.md>) · [Call functions →](<03_Call_functions.md>) · section 2/6 of [Unit testing for Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Unit test code functions in Azure Databricks notebooks with pytest (Python), testthat (R), ScalaTest (Scala), and SQL UDFs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/testing](https://learn.microsoft.com/en-us/azure/databricks/notebooks/testing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes a simple set of example functions that determine the following:

- Whether a table exists in a database.
- Whether a column exists in a table.
- How many rows exist in a column for a value within that column.

These functions are intended to be simple, so that you can focus on the unit testing details in this page rather than focus on the functions themselves.

To get the best unit testing results, a function should return a single predictable outcome and be of a single data type. For example, to check whether something exists, the function should return a boolean value of true or false. To return the number of rows that exist, the function should return a non-negative, whole number. It should not, in the first example, return either false if something does not exist or the thing itself if it does exist. Likewise, for the second example, it should not return either the number of rows that exist or false if no rows exist.

You can add these functions to an existing Azure Databricks workspace as follows, in Python, R, Scala, or SQL.

### Python

The following code assumes you have [Configure Git integration for Git folders](<../../23_Developers/repos_setup/_index.md>), [added a repo](<../../23_Developers/git_operations_with_repos/_index.md>), and have the repo open in your Azure Databricks workspace.

[Create a file](<../../06_Data_guides/workspace_basics.md#create-a-new-file>) named `myfunctions.py` within the repo, and add the following contents to the file. Other examples in this page expect this file to be named `myfunctions.py`. You can use different names for your own files.

```python
import pyspark
from pyspark.sql import SparkSession
from pyspark.sql.functions import col

# Because this file is not a Databricks notebook, you
# must create a Spark session. Databricks notebooks
# create a Spark session for you by default.
spark = SparkSession.builder \
                    .appName('integrity-tests') \
                    .getOrCreate()

# Does the specified table exist in the specified database?
def tableExists(tableName, dbName):
  return spark.catalog.tableExists(f"{dbName}.{tableName}")

# Does the specified column exist in the given DataFrame?
def columnExists(dataFrame, columnName):
  if columnName in dataFrame.columns:
    return True
  else:
    return False

# How many rows are there for the specified value in the specified column
# in the given DataFrame?
def numRowsInColumnForValue(dataFrame, columnName, columnValue):
  df = dataFrame.filter(col(columnName) == columnValue)

  return df.count()
```

### R

The following code assumes you have [Configure Git integration for Git folders](<../../23_Developers/repos_setup/_index.md>), [added a repo](<../../23_Developers/git_operations_with_repos/_index.md>), and have the repo open in your Azure Databricks workspace.

[Create a file](<../../06_Data_guides/workspace_basics.md#create-a-new-file>) named `myfunctions.r` within the repo, and add the following contents to the file. Other examples in this page expect this file to be named `myfunctions.r`. You can use different names for your own files.

```r
library(SparkR)

# Does the specified table exist in the specified database?
table_exists <- function(table_name, db_name) {
  tableExists(paste(db_name, ".", table_name, sep = ""))
}

# Does the specified column exist in the given DataFrame?
column_exists <- function(dataframe, column_name) {
  column_name %in% colnames(dataframe)
}

# How many rows are there for the specified value in the specified column
# in the given DataFrame?
num_rows_in_column_for_value <- function(dataframe, column_name, column_value) {
  df = filter(dataframe, dataframe[[column_name]] == column_value)

  count(df)
}
```

### Scala

Create a [Scala notebook](<../notebooks_manage.md#create-a-notebook>) named `myfunctions` with the following contents. Other examples in this page expect this notebook to be named `myfunctions`. You can use different names for your own notebooks.

```scala
import org.apache.spark.sql.DataFrame
import org.apache.spark.sql.functions.col

// Does the specified table exist in the specified database?
def tableExists(tableName: String, dbName: String) : Boolean = {
  return spark.catalog.tableExists(dbName + "." + tableName)
}

// Does the specified column exist in the given DataFrame?
def columnExists(dataFrame: DataFrame, columnName: String) : Boolean = {
  val nameOfColumn = null

  for(nameOfColumn <- dataFrame.columns) {
    if (nameOfColumn == columnName) {
      return true
    }
  }

  return false
}

// How many rows are there for the specified value in the specified column
// in the given DataFrame?
def numRowsInColumnForValue(dataFrame: DataFrame, columnName: String, columnValue: String) : Long = {
  val df = dataFrame.filter(col(columnName) === columnValue)

  return df.count()
}
```

### SQL

The following code assumes you have the third-party sample dataset [diamonds](<../../06_Data_guides/databricks_datasets.md>) within a schema named `default` within a catalog named `main` that is accessible from your Azure Databricks workspace. If the catalog or schema that you want to use has a different name, then change one or both of the following `USE` statements to match.

Create a [SQL notebook](<../notebooks_manage.md#create-a-notebook>) and add the following contents to this new notebook. Then [attach](<../notebook_compute.md#attach>) the notebook to a cluster and [run](<../run_notebook.md>) the notebook to add the following SQL UDFs to the specified catalog and schema.

Note

The SQL UDFs `table_exists` and `column_exists` work only with Unity Catalog. SQL UDF support for Unity Catalog is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

```sql
USE CATALOG main;
USE SCHEMA default;

CREATE OR REPLACE FUNCTION table_exists(catalog_name STRING,
                                        db_name      STRING,
                                        table_name   STRING)
  RETURNS BOOLEAN
  RETURN if(
    (SELECT count(*) FROM system.information_schema.tables
     WHERE table_catalog = table_exists.catalog_name
       AND table_schema  = table_exists.db_name
       AND table_name    = table_exists.table_name) > 0,
    true,
    false
  );

CREATE OR REPLACE FUNCTION column_exists(catalog_name STRING,
                                         db_name      STRING,
                                         table_name   STRING,
                                         column_name  STRING)
  RETURNS BOOLEAN
  RETURN if(
    (SELECT count(*) FROM system.information_schema.columns
     WHERE table_catalog = column_exists.catalog_name
       AND table_schema  = column_exists.db_name
       AND table_name    = column_exists.table_name
       AND column_name   = column_exists.column_name) > 0,
    true,
    false
  );

CREATE OR REPLACE FUNCTION num_rows_for_clarity_in_diamonds(clarity_value STRING)
  RETURNS BIGINT
  RETURN SELECT count(*)
         FROM main.default.diamonds
         WHERE clarity = clarity_value
```
