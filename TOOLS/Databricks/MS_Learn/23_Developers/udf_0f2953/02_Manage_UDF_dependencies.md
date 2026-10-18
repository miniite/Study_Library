---
id: "TOOLS/Databricks/MS_Learn/23_Developers/udf_0f2953/02_Manage_UDF_dependencies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined functions in Databricks Connect for Python - Manage UDF dependencies

[← Define a UDF](<01_Define_a_UDF.md>) · [Automatic management of UDF dependencies →](<03_Automatic_management_of_UDF_depend.md>) · section 2/4 of [User-defined functions in Databricks Connect for Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn about how to use user-defined functions (UDFs) with Databricks Connect for Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) and requires Databricks Connect for Python 16.4 or above, and a cluster running Databricks Runtime 16.4 or above. To use this feature, enable the preview **Enhanced Python UDFs in Unity Catalog** in your workspace.

Databricks Connect supports specifying Python dependencies that are required for UDFs. These dependencies are installed on Databricks compute as part of the UDF's Python environment.

This feature allows users to specify dependencies that the UDF needs in addition to the packages provided in the base environment. It can also be used to install a different version of the package from what is provided in the [base environment](#base-env).

Dependencies can be installed from the following sources:

- PyPI packages
  - PyPI packages can be specified according to [PEP 508](https://peps.python.org/pep-0508/), for example, `dice`, `pyjokes<1` or `simplejson==3.19.*`.
- Packages stored in Unity Catalog volumes
  - Both built distributions (`.whl`) and source distributions (`.tar.gz`) are supported.
  - Unity Catalog volumes packages can be specified as `dbfs:<path>`, for example, `dbfs:/Volumes/users/someone@example.com/wheels/my_private_dep-3.20.2-py3-none-any.whl` or `dbfs:/Volumes/users/someone@example.com/tars/my_private_dep-4.0.0.tar.gz`.
  - The user must be granted `READ_FILE` permission on the file in the re:[UC] volume. Granting this permission to all account users automatically enables this for new users.
- Local packages, folders, and Python files
  - Local built distributions (`.whl`), source distributions (`.tar.gz`), folders and Python files can be specified as `local:<path>`, for example: `local:/path/to/my_private_dep-3.20.2-py3-none-any.whl`, `local:/path/to/my_private_dep-4.0.0.tar.gz`, `local:/path/to/my_folder`, `local:/path/to/my_file.py`.
  - Both absolute and relative paths are supported, for example: `local:/path/to/my_file.py` or `local:./path/to/my_file.py`.

To include custom dependencies in your UDF, specify them in an environment using `withDependencies`, then use that environment to create a Spark session. The dependencies are installed on your Databricks compute and will be available in all UDFs that use this Spark session.

The following code declares the PyPI package `dice` as a dependency:

```python
from databricks.connect import DatabricksSession, DatabricksEnv
env = DatabricksEnv().withDependencies("dice==3.1.0")
spark = DatabricksSession.builder.withEnvironment(env).getOrCreate()
```

Or, to specify a dependency of a wheel in a volume:

```python
from databricks.connect import DatabricksSession, DatabricksEnv

env = DatabricksEnv().withDependencies("/Volumes/users/someone@example.com/wheels/my_private_dep-3.20.2-py3-none-any.whl")
spark = DatabricksSession.builder.withEnvironment(env).getOrCreate()
```

### Behavior in Databricks notebooks and jobs

In notebooks and jobs, UDF dependencies need to be installed directly in the REPL. Databricks Connect validates the REPL Python environment by verifying that all specified dependencies are already installed and throws an exception if any are not installed. Notebook environment validation runs for both PyPI and Unity Catalog volume dependencies, but not for local dependencies.

### Limitations

- UDF dependencies support for `pyspark.sql.streaming.DataStreamWriter.foreach` requires Databricks Connect for Python 18.0 or above, and a cluster running Databricks Runtime 18.0 or above.
- UDF dependencies support for `pyspark.sql.streaming.DataStreamWriter.foreachBatch` requires Databricks Connect for Python 18.0 or above, and a cluster running Databricks Runtime 18.0 or above. The feature is not supported on serverless.
- UDF dependencies support for local packages, folders, and Python files requires Databricks Connect for Python 18.1 or above, and a cluster running Databricks Runtime 18.1 or above.
- UDF dependencies are not supported for pandas aggregation UDFs over window functions.
- Unity Catalog volumes packages and local packages must be packaged following the standard Python packaging specifications from [PEP-427](https://peps.python.org/pep-0427/) or later for wheel built distributions and [PEP-241](https://peps.python.org/pep-0241/) or later for tar source distributions. For more information on Python packaging standards, see the [PyPA documentation](https://packaging.python.org/en/latest/specifications/).

### Examples

The following example defines PyPI and volumes dependencies in an environment, creates a session with that environment, then defines and calls UDFs that use those dependencies:

```python
from databricks.connect import DatabricksSession, DatabricksEnv
from pyspark.sql.functions import udf, col, pandas_udf
from pyspark.sql.types import IntegerType, LongType, StringType
import pandas as pd

pypi_deps = ["pyjokes>=0.8,<1"]

volumes_deps = [
    # Example library from: https://pypi.org/project/dice/#files
    "/Volumes/main/someone@example.com/test/dice-4.0.0.tar.gz",
]

local_deps = [
    # Example library from: https://pypi.org/project/simplejson/#files
    "local:./test/simplejson-3.20.2-py3-none-any.whl",
]

env = DatabricksEnv().withDependencies(pypi_deps).withDependencies(volumes_deps).withDependencies(local_deps)
spark = DatabricksSession.builder.withEnvironment(env).getOrCreate()

# UDFs
@udf(returnType=StringType())
def get_joke():
    from pyjokes import get_joke
    return get_joke()

@udf(returnType=IntegerType())
def double_and_json_parse(x):
    import simplejson
    return simplejson.loads(simplejson.dumps(x * 2))

@pandas_udf(returnType=LongType())
def multiply_and_add_roll(a: pd.Series, b: pd.Series) -> pd.Series:
    import dice
    return a * b + dice.roll(f"1d10")[0]

df = spark.range(1, 10)
df = df.withColumns({
    "joke": get_joke(),
    "doubled": double_and_json_parse(col("id")),
    "mutliplied_with_roll": multiply_and_add_roll(col("id"), col("doubled"))
})
df.show()
```
