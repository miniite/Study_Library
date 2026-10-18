---
id: "TOOLS/Databricks/MS_Learn/23_Developers/unity_catalog/05_Extend_UDFs_using_custom_dependenc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL and Python user-defined functions (UDFs) in Unity Catalog - Extend UDFs using custom dependencies

[← Use secrets in a Python UDF](<04_Use_secrets_in_a_Python_UDF.md>) · [Share UDFs in Unity Catalog →](<06_Share_UDFs_in_Unity_Catalog.md>) · section 5/10 of [SQL and Python user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Create, govern, and share scalar and Batch Python and SQL UDFs in Unity Catalog, with custom dependencies, secrets, and service credentials.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

To install custom dependencies from the internet on a serverless SQL warehouse, your workspace must have the Public Preview feature **Enable networking for isolated workloads in Serverless SQL Warehouses** enabled on the [Previews page](<../../25_Administration/manage_previews.md>).

You can extend the capabilities of Unity Catalog Python UDFs beyond the Databricks Runtime environment by defining custom dependencies for external libraries.

### Requirements

Custom dependencies for Unity Catalog UDFs are supported on the following compute types:

- Serverless notebooks and jobs
- Classic all-purpose compute using Databricks Runtime version 16.2 and above
- Pro or serverless SQL warehouse

### Dependency sources

Install dependencies from the following sources:

- **PyPI packages**
- **Files stored in Unity Catalog volumes**
  See [Permissions for dependencies in Unity Catalog volumes](#dependency-permissions).
- **Files available at public URLs**
  Your workspace network security rules must allow access to public URLs. See [Requirements](#custom-dependency-requirements).

Note

If your workspace restricts serverless network access, you must configure network security rules to allow the public URLs. See [Set egress rules](<../../26_Security_compliance/manage_network_policies/_index.md>).

### Permissions for dependencies in Unity Catalog volumes

The function creator must have `READ VOLUME` on a source volume to add a dependency from that volume to a UDF.

For a UDF whose definition explicitly sets `environment_version` to `6` or above, callers need `EXECUTE` on the UDF but do not need `READ VOLUME` on the source volume. If the UDF definition omits `environment_version`, sets it to `None`, or sets it to an earlier version, callers must also have `READ VOLUME` on the source volume.

### Define dependencies

Use the `ENVIRONMENT` section of the UDF definition to specify dependencies:

```sql
CREATE OR REPLACE FUNCTION my_catalog.my_schema.mixed_process(data STRING)
RETURNS STRING
LANGUAGE PYTHON
ENVIRONMENT (
  dependencies = '["simplejson==3.19.3", "/Volumes/my_catalog/my_schema/my_volume/packages/custom_package-1.0.0.whl", "https://my-bucket.s3.amazonaws.com/packages/special_package-2.0.0.whl?Expires=2043167927&Signature=abcd"]',
  environment_version = '6'
)
AS $$
import simplejson as json
import custom_package
return json.dumps(custom_package.process(data))
$$;
```

The `ENVIRONMENT` section contains the following fields:

| Field | Description | Type | Example usage |
| --- | --- | --- | --- |
| `dependencies` | A list of comma-separated dependencies to install. Each entry is a string that conforms to the [pip Requirements File Format](https://pip.pypa.io/en/stable/reference/requirements-file-format/). | `STRING` | `dependencies = '["simplejson==3.19.3", "/Volumes/catalog/schema/volume/packages/my_package-1.0.0.whl"]'` `dependencies = '["https://my-bucket.s3.amazonaws.com/packages/my_package-2.0.0.whl?Expires=2043167927&Signature=abcd"]'` |
| `environment_version` | Specifies the environment version in which to run the UDF. This field is required whenever the `ENVIRONMENT` clause is present. A fixed environment version runs the UDF with a specific Python version and a set of preinstalled packages, independent of the Python version and packages in the underlying Databricks Runtime. Supported values are an environment version of 3 or above, such as `'6'`, or the string `'None'`. The value `'None'` selects the default Python environment. On classic compute, setting `environment_version` to a value other than `'None'` requires Databricks Runtime 18.2 or above. On Databricks Runtime 16.2 through 18.1, only `'None'` is supported. When fixed environment versions are supported, explicitly select one for predictable behavior. On serverless compute and on pro and serverless SQL warehouses, some features require an explicit environment version. Set `environment_version` to the required version or above in each UDF definition. Omitting the entire `ENVIRONMENT` clause or setting `environment_version = 'None'` does not enable those features. See [Python UDF feature requirements](#ga-feature-requirements). For classic compute version compatibility, see [Environment versions on classic compute](#classic-environment-versions). For the list of available versions, see [Environment versions](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/). | `STRING` | `environment_version = '6'` |

## Use Unity Catalog UDFs in PySpark

```python
from pyspark.sql.functions import expr

result = df.withColumn("bmi", expr("my_catalog.my_schema.calculate_bmi(weight_kg, height_m)"))
display(result)
```

## Upgrade a session-scoped UDF

Note

Syntax and semantics for Python UDFs in Unity Catalog differ from Python UDFs registered to the SparkSession. See [user-defined scalar functions - Python](<../python_e51cb7/_index.md>).

Given the following session-based UDF in a Azure Databricks notebook:

```python
from pyspark.sql.functions import udf
from pyspark.sql.types import StringType

@udf(StringType())
def greet(name):
    return f"Hello, {name}!"

# Using the session-based UDF
result = df.withColumn("greeting", greet("name"))
result.show()
```

To register this as a Unity Catalog function, use a SQL `CREATE FUNCTION` statement, as in the following example:

```sql
CREATE OR REPLACE FUNCTION my_catalog.my_schema.greet(name STRING)
RETURNS STRING
LANGUAGE PYTHON
AS $$
return f"Hello, {name}!"
$$
```
