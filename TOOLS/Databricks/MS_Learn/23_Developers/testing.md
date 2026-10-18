---
id: "TOOLS/Databricks/MS_Learn/23_Developers/testing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/testing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Testing for Databricks Connect for Python

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/testing)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to test functions that use Databricks Connect for Python by using pytest.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/testing](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/testing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers Databricks Connect for Databricks Runtime 13.3 LTS and above.

This article describes how to run tests using `pytest` with Databricks Connect for Databricks Runtime 13.3 LTS and above. To install Databricks Connect for Python, see [Install Databricks Connect for Python](<install_44c0b6.md>).

To get started with `pytest`, see [Get Started](https://docs.pytest.org/en/8.0.x/getting-started.html) in the `pytest` documentation.

Important

Databricks Connect and PySpark are mutually exclusive. For more information, see [Conflicting PySpark installations](<troubleshooting_8ea652.md#spark-conflict>).

Note

When running Databricks Connect from the terminal, `pytest` only works with the DEFAULT configuration profile. The profile should include the Databricks compute you want to use, either a cluster or serverless compute. For information about configuring compute, see [Compute configuration for Databricks Connect](<cluster_config/_index.md>).

For example, given the following file named `nyctaxi_functions.py` containing a `get_spark` function that returns a `SparkSession` instance and a `get_nyctaxi_trips` function that returns a `DataFrame` representing the `trips` table in the `samples` catalog's `nyctaxi` schema:

`nyctaxi_functions.py`:

```python
from databricks.connect import DatabricksSession
from pyspark.sql import DataFrame, SparkSession

def get_spark() -> SparkSession:
  spark = DatabricksSession.builder.getOrCreate()
  return spark

def get_nyctaxi_trips() -> DataFrame:
  spark = get_spark()
  df = spark.read.table("samples.nyctaxi.trips")
  return df
```

And given the following file named `main.py` that calls these `get_spark` and `get_nyctaxi_trips` functions:

`main.py`:

```python
from nyctaxi_functions import *

df = get_nyctaxi_trips()
df.show(5)
```

The following file named `test_nyctaxi_functions.py` tests whether the `get_spark` function returns a `SparkSession` instance and whether the `get_nyctaxi_trips` function returns a `DataFrame` that contains at least one row of data:

`test_nyctaxi_functions.py`:

```python
import pyspark.sql.connect.session
from nyctaxi_functions import *

def test_get_spark():
  spark = get_spark()
  assert isinstance(spark, pyspark.sql.connect.session.SparkSession)

def test_get_nyctaxi_trips():
  df = get_nyctaxi_trips()
  assert df.count() > 0
```

To run these tests, run the `pytest` command from the code project's root, which should produce test results similar to the following:

```bash
$ pytest
=================== test session starts ====================
platform darwin -- Python 3.11.7, pytest-8.1.1, pluggy-1.4.0
rootdir: <project-rootdir>
collected 2 items

test_nyctaxi_functions.py .. [100%]
======================== 2 passed ==========================
```
