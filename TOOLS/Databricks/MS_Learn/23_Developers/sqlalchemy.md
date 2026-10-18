---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sqlalchemy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqlalchemy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use SQLAlchemy with Azure Databricks

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqlalchemy)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the SQLAlchemy dialect for Databricks, included with the Databricks SQL Connector for Python, to use SQLAlchemy to read and write Databricks SQL on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqlalchemy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqlalchemy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides a [SQLAlchemy](https://www.sqlalchemy.org/) *dialect* (the system SQLAlchemy uses to communicate with various types of database API implementations and databases) for Azure Databricks. SQLAlchemy is a Python SQL toolkit and Object Relational Mapper (ORM). SQLAlchemy provides a suite of well known enterprise-level persistence patterns, designed for efficient and high-performing database access, adapted into a simple and Pythonic domain language. See [Features and Philosophy](https://www.sqlalchemy.org/features.html).

The SQLAlchemy dialect for Azure Databricks needs to be installed to use the SQLAlchemy features with Azure Databricks. This article covers SQLAlchemy dialect for Azure Databricks version 1.0 and 2.0, which will be based on Databricks SQL Connector for Python version 4.0.0 or above.

## Requirements

- A development machine running Python >=3.8 and <=3.11.
- Databricks recommends that you use Python virtual environments, such as those provided by [venv](https://docs.python.org/3/library/venv.html) that are included with Python. Virtual environments help to ensure that you are using the correct versions of Python and the Databricks SQL Connector for Python together. Setting up and using virtual environments is outside of the scope of this article. For more information, see [Creating virtual environments](https://packaging.python.org/en/latest/tutorials/installing-packages/#creating-and-using-virtual-environments).
- An existing [cluster](<../18_Compute/compute.md>) or [SQL warehouse](<../18_Compute/sql_warehouse.md>).

## Get started

- Install databricks-sqlalchemy for SQLAlchemy v1 using `pip install databricks-sqlalchemy~=1.0` or for SQLAlchemy v2 using `pip install databricks-sqlalchemy`. For version information, see the [databricks-sqlalchemy release history](https://pypi.org/project/databricks-sqlalchemy/#history).
- Gather the following information for the cluster or SQL warehouse that you want to use:

  ### Cluster

  - The server hostname of the cluster. You can get this from the **Server Hostname** value in the **[Advanced Options > JDBC/ODBC](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details)** tab for your cluster.
  - The HTTP path of the cluster. You can get this from the **HTTP Path** value in the **[Advanced Options > JDBC/ODBC](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details)** tab for your cluster.

  ### SQL warehouse

  - The server hostname of the SQL warehouse. You can get this from the **Server Hostname** value in the [Connection Details](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) tab for your SQL warehouse.
  - The HTTP path of the SQL warehouse. You can get this from the **HTTP Path** value in the [Connection Details](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) tab for your SQL warehouse.

## Authentication

The SQLAlchemy dialect for Azure Databricks supports Azure Databricks [personal access token authentication](<pat/_index.md>).

To create an Azure Databricks personal access token, follow the steps in [Create personal access tokens for workspace users](<pat/_index.md>).

To authenticate the SQLAlchemy dialect, use the following code snippet. This snippet assumes that you have set the following environment variables:

- `DATABRICKS_TOKEN`, set to the Azure Databricks personal access token.
- `DATABRICKS_SERVER_HOSTNAME`set to the **Server Hostname** value for your cluster or SQL warehouse.
- `DATABRICKS_HTTP_PATH`, set to **HTTP Path** value for your cluster or SQL warehouse.
- `DATABRICKS_CATALOG`, set to the target catalog in Unity Catalog.
- `DATABRICKS_SCHEMA`, set to the target schema (also known as a database) in Unity Catalog.

To set environment variables, see your operating system's documentation.

```python
import os
from sqlalchemy import create_engine

access_token    = os.getenv("DATABRICKS_TOKEN")
server_hostname = os.getenv("DATABRICKS_SERVER_HOSTNAME")
http_path       = os.getenv("DATABRICKS_HTTP_PATH")
catalog         = os.getenv("DATABRICKS_CATALOG")
schema          = os.getenv("DATABRICKS_SCHEMA")

engine = create_engine(
  url = f"databricks://token:{access_token}@{server_hostname}?" +
        f"http_path={http_path}&catalog={catalog}&schema={schema}"
)

# ...
```

You use the preceding `engine` variable to connect to your specified catalog and schema through your Azure Databricks compute resource.

## SQLAlchemy v1

For connection examples, refer this [example.py](https://github.com/databricks/databricks-sqlalchemy/blob/v1/main/example.py)

## SQLAlchemy v2

For connection examples, see the following section and the [sqlalchemy\_example.py](https://github.com/databricks/databricks-sqlalchemy/blob/main/sqlalchemy_example.py) file in GitHub.

## DBAPI reference

- [databricks-sqlalchemy v1](https://github.com/databricks/databricks-sqlalchemy/tree/v1/main) GitHub repository
- [SQLAlchemy v1 README.md](https://github.com/databricks/databricks-sqlalchemy/blob/v1/main/README.md)
- [databricks-sqlalchemy v2](https://github.com/databricks/databricks-sqlalchemy/tree/main) GitHub repository
- [SQLAlchemy v2 README.md](https://github.com/databricks/databricks-sqlalchemy/blob/main/README.md)

## Additional resources

- [SQLAlchemy 1 Unified Tutorial](https://docs.sqlalchemy.org/en/14/tutorial/index.html)
- [SQLAlchemy 2 Unified Tutorial](https://docs.sqlalchemy.org/en/20/tutorial/index.html)
