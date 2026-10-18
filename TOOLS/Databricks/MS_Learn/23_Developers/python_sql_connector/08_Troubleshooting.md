---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_sql_connector/08_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Connector for Python - Troubleshooting

[← Telemetry collection](<07_Telemetry_collection.md>) · [overview ↑](<_index.md>) · section 8/8 of [Databricks SQL Connector for Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Demonstrates how to use the Databricks SQL Connector for Python, a Python library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### `tokenAuthWrapperInvalidAccessToken: Invalid access token` message

**Issue**: When you run your code, you see a message similar to `Error during request to server: tokenAuthWrapperInvalidAccessToken: Invalid access token`.

**Possible cause**: The value passed to `access_token` is not a valid Azure Databricks personal access token.

**Recommended fix**: Check that the value passed to `access_token` is correct and try again.

### `gaierror(8, 'nodename nor servname provided, or not known')` message

**Issue**: When you run your code, you see a message similar to `Error during request to server: gaierror(8, 'nodename nor servname provided, or not known')`.

**Possible cause**: The value passed to `server_hostname` is not the correct host name.

**Recommended fix**: Check that the value passed to `server_hostname` is correct and try again.

For more information on finding the server hostname, see [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).

### `IpAclError` message

**Issue**: When you run your code, you see the message `Error during request to server: IpAclValidation` when you try to use the
connector on an Azure Databricks notebook.

**Possible cause**: You may have IP allow listing enabled for the Azure Databricks workspace. With IP allow listing, connections
from Spark clusters back to the control plane are not allowed by default.

**Recommended fix**: Ask your administrator to add the compute plane subnet to the IP allow list.

## Additional resources

For more information, see:

- The [Databricks SQL Connector for Python](https://github.com/databricks/databricks-sql-python) repository on GitHub
- [Data types](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-datatypes)
- [Built-in Types](https://docs.python.org/library/stdtypes.html) (for `bool`, `bytearray`, `float`, `int`, and `str`) on the Python website
- [datetime](https://docs.python.org/library/datetime.html) (for `datetime.date` and `datatime.datetime`) on the Python website
- [decimal](https://docs.python.org/library/decimal.html) (for `decimal.Decimal`) on the Python website
- [Built-in Constants](https://docs.python.org/3/library/constants.html) (for `NoneType`) on the Python website
