---
id: "TOOLS/Databricks/MS_Learn/23_Developers/udf_0f2953/03_Automatic_management_of_UDF_depend"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined functions in Databricks Connect for Python - Automatic management of UDF dependencies

[← Manage UDF dependencies](<02_Manage_UDF_dependencies.md>) · [Python base environment →](<04_Python_base_environment.md>) · section 3/4 of [User-defined functions in Databricks Connect for Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn about how to use user-defined functions (UDFs) with Databricks Connect for Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) and requires Databricks Connect for Python 18.1 or above, Python 3.12 on your local machine, and a cluster running Databricks Runtime 18.1 or above. To use this feature, enable the preview **Enhanced Python UDFs in Unity Catalog** in your workspace.

The Databricks Connect `withAutoDependencies()` API enables automatic discovery and upload of local modules and public PyPI dependencies used in the import statements in your UDFs. It removes the need to manually specify dependencies.

The following code enables automatic dependency management:

```python
from databricks.connect import DatabricksSession, DatabricksEnv

env = DatabricksEnv().withAutoDependencies(upload_local=True, use_index=True)
spark = DatabricksSession.builder.withEnvironment(env).getOrCreate()
```

The `withAutoDependencies()` method accepts the following parameters:

- `upload_local`: When set to `True`, local modules imported in your UDFs are automatically discovered, packaged, and uploaded to UDF sandbox.
- `use_index`: When set to `True`, public PyPI dependencies used in your UDFs are automatically discovered and installed on Azure Databricks compute. The discovery process uses the installed packages on your local machine to determine versions, ensuring consistency between your local environment and the remote execution environment.

### Limitations

- Dynamic imports (for example, `importlib.import_module("foo")`) are not supported.
- Namespace packages (for example, `azure.eventhub` and `google.cloud.aiplatform`) are not supported.
- Dependencies installed using direct-URL references are not supported. This includes those installed from local wheel files.
- Dependencies installed from private package indices are not supported. Packages installed this way can't be distinguished from packages installed from the public PyPI.
- Dependency discovery doesn't work in a Python shell. Only Python scripts, IPython shell and Jupyter Notebooks are supported.

### Examples

The following example demonstrates automatic dependency management with both local modules and PyPI packages. This example requires that you have installed `simplejson` and `dice` (using `pip install simplejson dice`).

First, create local helper modules:

```python
# my_helper.py
def double(x):
    return 2 * x
```

```python
# my_json.py
import simplejson

def loads(x):
    return simplejson.loads(x)

def dumps(x):
    return simplejson.dumps(x)
```

Then, in your main script, import these modules and use them in UDFs:

```python
# main.py
import dice as dc
from databricks.connect import DatabricksSession, DatabricksEnv
from pyspark.sql.functions import col, udf
from pyspark.sql.types import IntegerType, FloatType

import my_json
from my_helper import double

env = DatabricksEnv().withAutoDependencies(upload_local=True, use_index=True)
spark = DatabricksSession.builder.withEnvironment(env).getOrCreate()

@udf(returnType=IntegerType())
def double_and_json_parse(x):
    return my_json.loads(my_json.dumps(double(x)))

@udf(returnType=FloatType())
def sum_and_add_noise(x, y):
    return x + y + (dc.roll("d6")[0] / 6)

df = spark.range(1, 10)
df = df.withColumns({
    "doubled": double_and_json_parse(col("id")),
    "summed_with_noise": sum_and_add_noise(col("id"), col("doubled")),
})
df.show()
```

### Logging

To output discovered dependencies, set the `SPARK_CONNECT_LOG_LEVEL` environment variable to `info` or `debug`. Alternatively, configure the Python logging framework:

```python
import logging
logging.basicConfig(level=logging.INFO)
```

The relevant logs are emitted by the `databricks.connect.auto_dependencies` module, for example:

```
DEBUG:databricks.connect.auto_dependencies.discovery:Discovered local module: my_json
DEBUG:databricks.connect.auto_dependencies.discovery:Discovered local module: my_helper
DEBUG:databricks.connect.auto_dependencies.discovery:Discovered distribution: simplejson for module simplejson
DEBUG:databricks.connect.auto_dependencies.discovery:Discovered distribution: dice for module dice
INFO:databricks.connect.auto_dependencies.hook:Synced zip artifact for: my_json
INFO:databricks.connect.auto_dependencies.hook:Synced zip artifact for: my_helper
INFO:databricks.connect.auto_dependencies.hook:Updated simplejson with auto-detected version ==3.20.2
INFO:databricks.connect.auto_dependencies.hook:Updated dice with auto-detected version ==4.0.0
```
