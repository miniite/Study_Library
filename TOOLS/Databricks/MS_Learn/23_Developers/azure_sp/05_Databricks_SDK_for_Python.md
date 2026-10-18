---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_sp/05_Databricks_SDK_for_Python"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with Microsoft Entra service principals - Databricks SDK for Python

[← Terraform](<04_Terraform.md>) · [Databricks SDK for Java →](<06_Databricks_SDK_for_Java.md>) · section 5/7 of [Authenticate with Microsoft Entra service principals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn how to set up authentication for Azure Databricks by using Microsoft Entra service principals.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For [account-level operations](https://docs.databricks.com/api/account), for [default authentication](<../unified_auth.md#order-of-eval>):

```python
from databricks.sdk import AccountClient

a = AccountClient()
# ...
```

For direct configuration, replace the function calls with code that gets values from the console or some other configuration store, such as [Azure KeyVault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview). In this case, the Azure Databricks account console URL is `https://accounts.azuredatabricks.net`:

```python
from databricks.sdk import AccountClient

a = AccountClient(
  host                = get_account_console_url(),
  account_id          = get_account_id(),
  azure_tenant_id     = get_azure_tenant_id(),
  azure_client_id     = get_azure_client_id(),
  azure_client_secret = get_azure_client_secret()
)
# ...
```

For [workspace-level operations](https://docs.databricks.com/api/workspace), for [default authentication](<../unified_auth.md#order-of-eval>):

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()
# ...
```

For direct configuration, replace the function calls with code that gets values from the console or some other configuration store, such as [Azure KeyVault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview). In this case, the host is the Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`:

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient(
  host                = get_workspace_url(),
  azure_tenant_id     = get_azure_tenant_id(),
  azure_client_id     = get_azure_client_id(),
  azure_client_secret = get_azure_client_secret()
)
# ...
```

Databricks recommends using `host` and explicitly assigning the Microsoft Entra service principal to the workspace. Alternatively, use `azure_workspace_resource_id` with the Azure resource ID. This approach requires Contributor or Owner permissions on the Azure resource, or a custom role with specific Azure Databricks permissions.

For more information about authenticating with Databricks tools and SDKs that use Python and that implement [Databricks unified authentication](<../unified_auth.md>), see:

- [Set up the Databricks Connect client for Python](<../install_44c0b6.md#set-up-the-client>)
- [Set up authorization for the Databricks IDE extension](<../authentication.md>)
- [Authenticate the Databricks SDK for Python with your Azure Databricks account or workspace](<../sdk_python/_index.md>)
