---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_sp/07_Databricks_SDK_for_Go"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with Microsoft Entra service principals - Databricks SDK for Go

[← Databricks SDK for Java](<06_Databricks_SDK_for_Java.md>) · [overview ↑](<_index.md>) · section 7/7 of [Authenticate with Microsoft Entra service principals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to set up authentication for Azure Databricks by using Microsoft Entra service principals.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For [account-level operations](https://docs.databricks.com/api/account), for [default authentication](<../unified_auth.md#order-of-eval>):

```go
import (
  "github.com/databricks/databricks-sdk-go"
)
// ...
a := databricks.Must(databricks.NewAccountClient())
// ...
```

For direct configuration, replace the function calls with code that gets values from the console or some other configuration store, such as [Azure KeyVault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview). In this case, the Azure Databricks account console URL is `https://accounts.azuredatabricks.net`:

```go
import (
  "github.com/databricks/databricks-sdk-go"
)
// ...
a := databricks.Must(databricks.NewAccountClient(&databricks.Config{
  Host:              getAccountConsoleUrl(),
  AccountId:         getAccountId(),
  AzureTenantId:     getAzureTenantId(),
  AzureClientId:     getAzureClientId(),
  AzureClientSecret: getAzureClientSecret(),
}))
// ...
```

For [workspace-level operations](https://docs.databricks.com/api/workspace), for [default authentication](<../unified_auth.md#order-of-eval>):

```go
import (
  "github.com/databricks/databricks-sdk-go"
)
// ...
w := databricks.Must(databricks.NewWorkspaceClient())
// ...
```

For direct configuration, replace the function calls with code that gets values from the console or some other configuration store, such as [Azure KeyVault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview). In this case, the host is the Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`:

```go
import (
  "github.com/databricks/databricks-sdk-go"
)
// ...
w := databricks.Must(databricks.NewWorkspaceClient(&databricks.Config{
  Host:              getWorkspaceUrl(),
  AzureTenantId:     getAzureTenantId(),
  AzureClientId:     getAzureClientId(),
  AzureClientSecret: getAzureClientSecret(),
}))
// ...
```

Databricks recommends using `Host` and explicitly assigning the Microsoft Entra service principal to the workspace. Alternatively, use `AzureWorkspaceResourceId` with the Azure resource ID. This approach requires Contributor or Owner permissions on the Azure resource, or a custom role with specific Azure Databricks permissions.

For more information about authenticating with Databricks tools and SDKs that use Go and that implement [Databricks client unified authentication](<../unified_auth.md>), see [Authenticate the Databricks SDK for Go with your Azure Databricks account or workspace](<../sdk_go/_index.md>).

## Additional resources

- [Databricks unified authentication](<../unified_auth.md>)
- [Authorize service principal access to Azure Databricks with OAuth](<../oauth_m2m/_index.md>)
- [Service principals](<../../25_Administration/service_principals.md>)
- [Provision a service principal by using Terraform](<../service_principals_1f882c/_index.md>)
