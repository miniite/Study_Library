---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_sql_connector/04_Use_the_Statement_Execution_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Connector for Python - Use the Statement Execution API

[← Examples](<03_Examples.md>) · [Testing →](<05_Testing.md>) · section 4/8 of [Databricks SQL Connector for Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Demonstrates how to use the Databricks SQL Connector for Python, a Python library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks SQL Connector for Python can connect using the [Statement Execution API](https://docs.databricks.com/api/statement-execution/v1/statement-execution), a REST-based execution path, instead of the default Thrift protocol. You must use this path to connect to [Lakehouse Real-Time](<../../18_Compute/real_time/_index.md>) compute.

The native client installs as an optional extra and requires **Python 3.10 or later**:

```shell
pip install "databricks-sql-connector[kernel]"
```

When you connect, pass `use_kernel=True`:

```py
from databricks import sql

connection = sql.connect(
    server_hostname=server_hostname,
    http_path=http_path,
    access_token=access_token,
    use_kernel=True,
)
with connection.cursor() as cursor:
    cursor.execute("SELECT 1")
    print(cursor.fetchall())
```

Note

This execution path is only used when you set `use_kernel=True`. Otherwise, the connector behaves as in previous versions. Some operations are not yet supported on this path and raise a "not supported" error.
