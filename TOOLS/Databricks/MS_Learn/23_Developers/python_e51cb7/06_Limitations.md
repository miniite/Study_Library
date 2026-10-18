---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_e51cb7/06_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python scalar user-defined functions (UDFs) - Limitations

[← Service credentials in Python UDFs](<05_Service_credentials_in_Python_UDFs.md>) · [overview ↑](<_index.md>) · section 6/6 of [Python scalar user-defined functions (UDFs)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Register and invoke Python scalar UDFs in Azure Databricks, including service credentials, secrets, named handlers, and custom dependencies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/python](https://learn.microsoft.com/en-us/azure/databricks/udf/python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following limitations apply to PySpark UDFs:

- **File access restrictions:** On Databricks Runtime 14.2 and below, PySpark UDFs on shared clusters cannot access Git folders, workspace files, or Unity Catalog Volumes.
- **Broadcast variables:** PySpark UDFs on standard access mode clusters and serverless compute do not support broadcast variables.

- **Memory limit on serverless**: PySpark UDFs on serverless compute have a memory limit of 1GB per PySpark UDF. Exceeding this limit results in an error of type [UDF\_PYSPARK\_USER\_CODE\_ERROR.MEMORY\_LIMIT\_SERVERLESS](https://learn.microsoft.com/en-us/azure/databricks/error-messages/udf-pyspark-user-code-error-error-class).
- **Memory limit on standard access mode**: PySpark UDFs on standard access mode have a memory limit based on the available memory of the instance type chosen. Exceeding available memory results in an error of type [UDF\_PYSPARK\_USER\_CODE\_ERROR.MEMORY\_LIMIT](https://learn.microsoft.com/en-us/azure/databricks/error-messages/udf-pyspark-user-code-error-error-class).
- **Network access in serverless SQL warehouses**: By default, Python UDFs in serverless SQL warehouses cannot make outbound network requests, and queries that attempt network calls hang indefinitely. To enable outbound network access, enable the Public Preview feature **Enable networking for isolated workloads in Serverless SQL Warehouses** in your workspace's [Previews page](<../../25_Administration/manage_previews.md>). Otherwise, use serverless compute or classic compute for UDFs that require network access.
