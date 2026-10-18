---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cache_output/04_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Managed Redis output binding for Azure Functions - Usage

[← Attributes](<03_Attributes.md>) · [overview ↑](<_index.md>) · section 4/4 of [Azure Managed Redis output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to use Redis output binding on an Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The output returns a string, which is the key of the cache entry on which apply the specific command.

There are three types of connections that are allowed from an Azure Functions instance to a Redis Cache in your deployments. For local development, you can also use service principal secrets. Use the `appsettings` to configure each of the following types of client authentication, assuming the `Connection` was set to `Redis` in the function.

> **Important**
> For optimal security, your function app should use Microsoft Entra ID with managed identities to authorize requests against your cache, if possible. Authorization by using Microsoft Entra ID and managed identities provides superior security and ease of use over shared access key authorization. For more information about using managed identities with your cache, see [Use Microsoft Entra ID for cache authentication](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/cache-azure-active-directory-for-authentication).

## Related content

- [Introduction to Azure Functions](<../../01_Overview_and_Resources/functions_overview.md>)
- [Overview of Azure functions for Azure Redis](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache)
- [Redis connection string](<../functions_bindings_cache/03_Redis_connection_string.md#redis-connection-string>)
- [Multiple output bindings](<../../04_Languages_and_Development/dotnet_isolated_process_guide/13_Bindings.md#multiple-output-bindings>)
