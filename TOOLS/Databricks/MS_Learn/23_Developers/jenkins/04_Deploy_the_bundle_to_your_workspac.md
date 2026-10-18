---
id: "TOOLS/Databricks/MS_Learn/23_Developers/jenkins/04_Deploy_the_bundle_to_your_workspac"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD with Jenkins on Azure Databricks - Deploy the bundle to your workspace

[← Validate the Databricks Asset Bundle](<03_Validate_the_Databricks_Asset_Bund.md>) · [Test the Python wheel's component logic →](<05_Test_the_Python_wheel_s_component.md>) · section 4/8 of [CI/CD with Jenkins on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to set up a CI/CD pipeline on Azure Databricks using Jenkins, an open source automation server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Jenkins Pipeline's third stage, titled `Deploy Bundle`, is defined as follows:

```groovy
stage('Deploy Bundle') {
  sh """#!/bin/bash
        ${DBCLIPATH}/databricks bundle deploy -t ${BUNDLETARGET}
     """
}
```

This stage does two things:

1. Because the `artifact` mapping in the `databricks.yml` file is set to `whl`, this instructs the Databricks CLI to build the Python wheel file using the `setup.py` file in the specified location.
2. After the Python wheel file is built on your local development machine, the Databricks CLI deploys the built Python wheel file along with the specified Python files and notebooks to your Azure Databricks workspace. By default, Declarative Automation Bundles deploys the Python wheel file and other files to `/Workspace/Users/<your-username>/.bundle/<bundle-name>/<target-name>`.

To enable the Python wheel file to be built as specified in the `databricks.yml` file, create the following folders and files in the root of your cloned repository on your local machine.

To define the logic and the unit tests for the Python wheel file that the notebook will run against, create two files named `addcol.py` and `test_addcol.py`, and add them to a folder structure named `python/dabdemo/dabdemo` within your repository's `Libraries` folder:

```
├── ...
├── Libraries
│    └── python
│          └── dabdemo
│                └── dabdemo
│                      ├── addcol.py
│                      └── test_addcol.py
├── ...
```

The `addcol.py` file contains a library function that is built later into a Python wheel file and then installed on an Azure Databricks cluster. This function adds a new column, populated by a literal, to an Apache Spark DataFrame:

```python
# Filename: addcol.py
import pyspark.sql.functions as F

def with_status(df):
  return df.withColumn("status", F.lit("checked"))
```

The `test_addcol.py` file contains tests to pass a mock DataFrame object to the `with_status` function, defined in `addcol.py`. The
result is then compared to a DataFrame object containing the expected values. If the values match, which in this case they do, the test passes:

```python
# Filename: test_addcol.py
import pytest
from pyspark.sql import SparkSession
from dabdemo.addcol import *

class TestAppendCol(object):

  def test_with_status(self):
    spark = SparkSession.builder.getOrCreate()

    source_data = [
      ("paula", "white", "paula.white@example.com"),
      ("john", "baer", "john.baer@example.com")
    ]

    source_df = spark.createDataFrame(
      source_data,
      ["first_name", "last_name", "email"]
    )

    actual_df = with_status(source_df)

    expected_data = [
      ("paula", "white", "paula.white@example.com", "checked"),
      ("john", "baer", "john.baer@example.com", "checked")
    ]
    expected_df = spark.createDataFrame(
      expected_data,
      ["first_name", "last_name", "email", "status"]
    )

    assert(expected_df.collect() == actual_df.collect())
```

To enable the Databricks CLI to correctly package this library code into a Python wheel file, create two files named `__init__.py` and `__main__.py` in the same folder as the preceding two files. Also, create a file named `setup.py` in the `python/dabdemo` folder:

```
├── ...
├── Libraries
│    └── python
│          └── dabdemo
│                ├── dabdemo
│                │    ├── __init__.py
│                │    ├── __main__.py
│                │    ├── addcol.py
│                │    └── test_addcol.py
│                └── setup.py
├── ...
```

The `__init__.py` file contains the library's version number and author. Replace `<my-author-name>` with your name:

```python
# Filename: __init__.py
__version__ = '0.0.1'
__author__ = '<my-author-name>'

import sys, os

sys.path.append(os.path.join(os.path.dirname(__file__), "..", ".."))
```

The `__main__.py` file contains the library's entry point:

```python
# Filename: __main__.py
import sys, os

sys.path.append(os.path.join(os.path.dirname(__file__), "..", ".."))

from addcol import *

def main():
  pass

if __name__ == "__main__":
  main()
```

The `setup.py` file contains additional settings for building the library into a Python wheel file. Replace `<my-url>`, `<my-author-name>@<my-organization>`, and `<my-package-description>` with meaningful values:

```python
# Filename: setup.py
from setuptools import setup, find_packages

import dabdemo

setup(
  name = "dabdemo",
  version = dabdemo.__version__,
  author = dabdemo.__author__,
  url = "https://<my-url>",
  author_email = "<my-author-name>@<my-organization>",
  description = "<my-package-description>",
  packages = find_packages(include = ["dabdemo"]),
  entry_points={"group_1": "run=dabdemo.__main__:main"},
  install_requires = ["setuptools"]
)
```
