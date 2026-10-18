---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_sp/06_Databricks_SDK_for_Java"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with Microsoft Entra service principals - Databricks SDK for Java

[← Databricks SDK for Python](<05_Databricks_SDK_for_Python.md>) · [Databricks SDK for Go →](<07_Databricks_SDK_for_Go.md>) · section 6/7 of [Authenticate with Microsoft Entra service principals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to set up authentication for Azure Databricks by using Microsoft Entra service principals.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For [account-level operations](https://docs.databricks.com/api/account), for [default authentication](<../unified_auth.md#order-of-eval>):

```java
import com.databricks.sdk.AccountClient;
// ...
AccountClient a = new AccountClient();
// ...
```

For direct configuration, replace the function calls with code that gets values from the console or some other configuration store, such as [Azure KeyVault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview). In this case, the Azure Databricks account console URL is `https://accounts.azuredatabricks.net`:

```java
import com.databricks.sdk.AccountClient;
import com.databricks.sdk.core.DatabricksConfig;
// ...
DatabricksConfig cfg = new DatabricksConfig()
  .setHost(getAccountConsoleUrl())
  .setAccountId(getAccountId())
  .setAzureTenantId(getAzureTenantId())
  .setAzureClientId(getAzureClientId())
  .setAzureClientSecret(getAzureClientSecret())
AccountClient a = new AccountClient(cfg);
// ...
```

For [workspace-level operations](https://docs.databricks.com/api/workspace), for [default authentication](<../unified_auth.md#order-of-eval>):

```java
import com.databricks.sdk.WorkspaceClient;
// ...
WorkspaceClient w = new WorkspaceClient();
// ...
```

For direct configuration, replace the function calls with code that gets values from the console or some other configuration store, such as [Azure KeyVault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview). In this case, the host is the Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`:

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.core.DatabricksConfig;
// ...
DatabricksConfig cfg = new DatabricksConfig()
  .setHost(getWorkspaceUrl())
  .setAzureTenantId(getAzureTenantId())
  .setAzureClientId(getAzureClientId())
  .setAzureClientSecret(getAzureClientSecret())
WorkspaceClient w = new WorkspaceClient(cfg);
// ...
```

Databricks recommends using `setHost` and explicitly assigning the Microsoft Entra service principal to the workspace. Alternatively, use `setAzureWorkspaceResourceId` with the Azure resource ID. This approach requires Contributor or Owner permissions on the Azure resource, or a custom role with specific Azure Databricks permissions.

For more information about authenticating with Databricks tools and SDKs that use Java and that implement [Databricks unified authentication](<../unified_auth.md>), see:

- [Set up the Databricks Connect client for Scala](<../install_be563c.md#set-up-the-client>) (the Databricks Connect client for Scala uses the included Databricks SDK for Java for authentication)
- [Authenticate the Databricks SDK for Java with your Azure Databricks account or workspace](<../sdk_java/_index.md>)
