---
id: "TOOLS/Databricks/MS_Learn/23_Developers/unity_catalog/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL and Python user-defined functions (UDFs) in Unity Catalog - Requirements

[← overview](<_index.md>) · [Creating SQL and Python UDFs in Unity Catalog →](<02_Creating_SQL_and_Python_UDFs_in_Un.md>) · section 1/10 of [SQL and Python user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Create, govern, and share scalar and Batch Python and SQL UDFs in Unity Catalog, with custom dependencies, secrets, and service credentials.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use UDFs in Unity Catalog, you must meet the following requirements:

- To use Python code in UDFs registered in Unity Catalog, you must use a serverless or pro SQL warehouse or a cluster running Databricks Runtime 13.3 LTS or above.
- If a view includes a Unity Catalog Python UDF, it fails on classic SQL warehouses.
- ARM instance support for Scala UDFs on Unity Catalog-enabled clusters is available in Databricks Runtime 15.2 and above.

Scalar and Batch Unity Catalog Python UDFs are generally available on all supported compute types.

### Python UDF feature requirements

Requirements vary by feature. Databricks Runtime 19 and environment version 6 are not general requirements for Unity Catalog Python UDFs.

For PySpark session UDFs on serverless notebooks or jobs, environment requirements refer to the session environment. For SQL-defined Python UDFs, they refer to `environment_version` in each function's `ENVIRONMENT` clause. Changing the session environment does not change an existing Unity Catalog function's environment. For example, a session using environment version 6 can call a Unity Catalog function defined with environment version 5.

| Feature | Requirements |
| --- | --- |
| [`ENVIRONMENT` clause and custom dependencies](#custom-dependencies) | Serverless notebooks and jobs; pro or serverless SQL warehouses; Databricks Runtime 16.2 or above on classic compute. On classic compute running Databricks Runtime 16.2 through 18.1, `environment_version` must be `'None'`. |
| [Batch Unity Catalog Python UDFs](<../python_batch_udf/_index.md>) | Serverless compute; pro and serverless SQL warehouses; Databricks Runtime 16.3 or above on classic compute |
| [Named handler for a scalar Python UDF](#named-handler) | Databricks Runtime 18.1 or above on classic compute. On serverless compute and on pro and serverless SQL warehouses, explicitly set the UDF's `environment_version` to `6` or above. |
| [Service credentials in a scalar Python UDF](<../python_e51cb7/_index.md>) | Databricks Runtime 18.1 or above on classic compute. On serverless compute and on pro and serverless SQL warehouses, explicitly set the UDF's `environment_version` to `6` or above. Classic compute does not require environment version 6. On serverless SQL warehouses, also enable the isolated-workload networking Public Preview. |
| [Service credentials in a Batch Unity Catalog Python UDF](<../python_batch_udf/_index.md>) | Serverless compute; pro and serverless SQL warehouses; Databricks Runtime 16.3 or above on classic compute. Environment version 6 is not required. On serverless SQL warehouses, also enable the isolated-workload networking Public Preview. |
| [Secrets in a scalar or Batch Unity Catalog Python UDF](#uc-secrets) | Explicitly set `environment_version` to `6` or above; serverless compute; pro and serverless SQL warehouses; Databricks Runtime 19 or above with standard access mode on classic compute. Direct invocation is not supported on dedicated access mode compute. |
| [PySpark-compatible `TIMESTAMP` input behavior](#timestamp-timezone) | Databricks Runtime 18.1 or above on classic compute. On serverless compute and on pro and serverless SQL warehouses, explicitly set the UDF's `environment_version` to `6` or above. |
| More than five UDF calls in a query | Databricks Runtime 18.1 or above on classic compute. On serverless compute and on pro and serverless SQL warehouses, explicitly set each UDF's `environment_version` to `6` or above. |

Existing UDFs and features that were available during Public Preview continue to work on applicable earlier runtime versions.

Environment version also determines whether callers need direct access to dependencies stored in a Unity Catalog volume. See [Permissions for dependencies in Unity Catalog volumes](#dependency-permissions).

### Environment versions on classic compute

On classic compute, setting `environment_version` to a value other than `'None'` requires Databricks Runtime 18.2 or above. On Databricks Runtime 16.2 through 18.1, set `environment_version = 'None'` whenever you use the `ENVIRONMENT` clause. The value `'None'` uses the default Python environment.

On Databricks Runtime 18.2 or above, for predictable behavior, Azure Databricks recommends explicitly setting a fixed `environment_version` in each Unity Catalog Python UDF definition. Choose a version that meets the UDF's feature requirements and follows these compatibility recommendations:

| Databricks Runtime version | Maximum recommended environment version |
| --- | --- |
| 18.2 through 18.x | 5 |
| 19.x | 6 |
