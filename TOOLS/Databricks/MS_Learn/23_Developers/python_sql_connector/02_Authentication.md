---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_sql_connector/02_Authentication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Connector for Python - Authentication

[← Requirements + Get started](<01_Requirements_Get_started.md>) · [Examples →](<03_Examples.md>) · section 2/8 of [Databricks SQL Connector for Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Demonstrates how to use the Databricks SQL Connector for Python, a Python library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks SQL Connector for Python supports the following Azure Databricks authentication types:

- [Databricks personal access token authentication](#auth-pat)
- [Microsoft Entra ID token authentication](#auth-entra)
- [OAuth machine-to-machine (M2M) authentication](#auth-m2m)
- [OAuth user-to-machine (U2M) authentication](#auth-u2m)

The Databricks SQL Connector for Python does not yet support the following Azure Databricks authentication types:

- [Authenticate with Azure managed identities](<../azure_mi/_index.md>)
- [Authenticate with Microsoft Entra service principals](<../azure_sp/_index.md>)
- [Authenticate with the Azure CLI](<../azure_cli/_index.md>)

### Databricks personal access token authentication

To use the Databricks SQL Connector for Python with Azure Databricks [personal access token authentication](<../pat/_index.md>), you must first create an Azure Databricks personal access token. To do so, follow the steps in [Create personal access tokens for workspace users](<../pat/_index.md>).

To authenticate the Databricks SQL Connector for Python, use the following code snippet. This snippet assumes that you have set the following environment variables:

- `DATABRICKS_SERVER_HOSTNAME`set to the **Server Hostname** value for your all-purpose compute or SQL warehouse.
- `DATABRICKS_HTTP_PATH`, set to **HTTP Path** value for your all-purpose compute or SQL warehouse.
- `DATABRICKS_TOKEN`, set to the Azure Databricks personal access token.

To set environment variables, see your operating system's documentation.

```python
from databricks import sql
import os

with sql.connect(server_hostname = os.getenv("DATABRICKS_SERVER_HOSTNAME"),
                 http_path       = os.getenv("DATABRICKS_HTTP_PATH"),
                 access_token    = os.getenv("DATABRICKS_TOKEN")) as connection:
# ...
```

### OAuth machine-to-machine (M2M) authentication

Databricks SQL Connector for Python versions 2.7.0 and above support [OAuth machine-to-machine (M2M) authentication](<../oauth_m2m/_index.md>). You must also install the [Databricks SDK for Python](<../sdk_python/_index.md>) 0.18.0 or above (for example by running `pip install databricks-sdk` or `python -m pip install databricks-sdk`).

To use the Databricks SQL Connector for Python with OAuth M2M authentication, you must do the following:

1. Create an Azure Databricks service principal in your Azure Databricks workspace, and create an OAuth secret for that service principal.

   To create the service principal and its OAuth secret, see [Authorize service principal access to Azure Databricks with OAuth](<../oauth_m2m/_index.md>). Make a note of the service principal's **UUID** or **Application ID** value, and the **Secret** value for the service principal's OAuth secret.
2. Give that service principal access to your all-purpose compute or warehouse.

   To give the service principal access to your all-purpose compute or warehouse, see [Compute permissions](<../../18_Compute/clusters_manage/_index.md>) or [Manage a SQL warehouse](<../../18_Compute/create/_index.md>).

To authenticate the Databricks SQL Connector for Python, use the following code snippet. This snippet assumes that you have set the following environment variables:

- `DATABRICKS_SERVER_HOSTNAME` set to the **Server Hostname** value for your all-purpose compute or SQL warehouse.
- `DATABRICKS_HTTP_PATH`, set to **HTTP Path** value for your all-purpose compute or SQL warehouse.
- `DATABRICKS_CLIENT_ID`, set to the service principal's **UUID** or **Application ID** value.
- `DATABRICKS_CLIENT_SECRET`, set to the **Secret** value for the service principal's OAuth secret.

To set environment variables, see your operating system's documentation.

```python
from databricks.sdk.core import Config, oauth_service_principal
from databricks import sql
import os

server_hostname = os.getenv("DATABRICKS_SERVER_HOSTNAME")

def credential_provider():
  config = Config(
    host          = f"https://{server_hostname}",
    client_id     = os.getenv("DATABRICKS_CLIENT_ID"),
    client_secret = os.getenv("DATABRICKS_CLIENT_SECRET"))
  return oauth_service_principal(config)

with sql.connect(server_hostname      = server_hostname,
                 http_path            = os.getenv("DATABRICKS_HTTP_PATH"),
                 credentials_provider = credential_provider) as connection:
# ...
```

### Microsoft Entra ID token authentication

To use the Databricks SQL Connector for Python with Microsoft Entra ID token authentication, you must provide the Databricks SQL Connector for Python with the Microsoft Entra ID token. To create a Microsoft Entra ID access token, do the following:

- For an Azure Databricks user, you can use the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli). See [Get Microsoft Entra ID tokens manually](<../aad_token_manual/_index.md>).
- For a Microsoft Entra ID service principal, see [Get tokens for service principals](<../aad_token_manual/02_Get_tokens_for_service_principals.md#get-tokens-for-service-principals>). To create a Microsoft Entra ID managed service principal, see [Service principals](<../../25_Administration/service_principals.md>).

Microsoft Entra ID tokens have a default lifetime of about 1 hour. To create a new Microsoft Entra ID token, repeat this process.

To authenticate the Databricks SQL Connector for Python, use the following code snippet. This snippet assumes that you have set the following environment variables:

- Set `DATABRICKS_SERVER_HOSTNAME` to the **Server Hostname** value for your all-purpose compute or SQL warehouse.
- Set `DATABRICKS_HTTP_PATH` to **HTTP Path** value for your all-purpose compute or SQL warehouse.
- Set `DATABRICKS_TOKEN` to the Microsoft Entra ID token.

To set environment variables, see your operating system's documentation.

```python
from databricks import sql
import os

with sql.connect(server_hostname = os.getenv("DATABRICKS_SERVER_HOSTNAME"),
                 http_path       = os.getenv("DATABRICKS_HTTP_PATH"),
                 access_token    = os.getenv("DATABRICKS_TOKEN")) as connection:
# ...
```

### OAuth user-to-machine (U2M) authentication

Databricks SQL Connector for Python versions 2.7.0 and above support [OAuth user-to-machine (U2M) authentication](<../oauth_u2m/_index.md>). You must also install the [Databricks SDK for Python](<../sdk_python/_index.md>) 0.19.0 or above (for example by running `pip install databricks-sdk` or `python -m pip install databricks-sdk`).

To authenticate the Databricks SQL Connector for Python with OAuth U2M authentication, use the following code snippet. OAuth U2M authentication uses real-time human sign-in and consent to authenticate the target Azure Databricks user account. This snippet assumes that you have set the following environment variables:

- Set `DATABRICKS_SERVER_HOSTNAME` to the **Server Hostname** value for your all-purpose compute or SQL warehouse.
- Set `DATABRICKS_HTTP_PATH` to **HTTP Path** value for your all-purpose compute or SQL warehouse.

To set environment variables, see your operating system's documentation.

```python
from databricks import sql
import os

with sql.connect(server_hostname = os.getenv("DATABRICKS_SERVER_HOSTNAME"),
                 http_path       = os.getenv("DATABRICKS_HTTP_PATH"),
                 auth_type       = "databricks-oauth") as connection:
# ...
```
