---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cache/03_Redis_connection_string"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Overview of Azure functions for Azure Redis - Redis connection string

[← Install bundle](<02_Install_bundle.md>) · [overview ↑](<_index.md>) · section 3/3 of [Overview of Azure functions for Azure Redis](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to use Azure Functions Azure Managed Redis
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Redis triggers and bindings have a required property that indicates the application setting or collection name that contains cache connection information. The Redis trigger or binding looks for an environmental variable holding the connection string with the name passed to the `Connection` parameter.

In local development, the `Connection` can be defined using the [local.settings.json](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local#local-settings-file) file. When deployed to Azure, [application settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings) can be used.

When connecting to a cache instance with an Azure function, you can use one of these kinds of connections in your deployments: 

**User-assigned managed identity**

A user-assigned managed identity must be associated with your function app, and that identity must also be granted explicit permissions in your cache service. For more information, see [Use Microsoft Entra ID for cache authentication](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/cache-azure-active-directory-for-authentication).

**System-assigned managed identity**

The built-in system-assigned managed identity must be enabled in your function app, and that identity must also be granted explicit permissions in your cache service. For more information, see [Use Microsoft Entra ID for cache authentication](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/cache-azure-active-directory-for-authentication).

**Connection string**

The connection string can be found on the [**Access keys**](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/cache-configure#access-keys) menu in the Azure Managed Redis or Azure Cache for Redis portal.

For optimal security, your function app should use Microsoft Entra ID with managed identities to authorize requests against your cache, if possible. Authorization by using Microsoft Entra ID and managed identities provides superior security and ease of use over shared access key authorization. For more information about using managed identities with your cache, see [Use Microsoft Entra ID for cache authentication](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/cache-azure-active-directory-for-authentication). 

**Service principal**

Connecting to the service using a service principal is only supported when running locally during development. A service principal linked to your account must be granted explicit permissions in your cache service.

---

These examples show the key name and value of app settings required to connect to each cache service based on the kind of client authentication, assuming that the `Connection` property in the binding is set to `Redis`.

**Azure Managed Redis**

```JSON
"Redis__redisHostName": "<cacheName>.<region>.redis.azure.net",
"Redis__principalId": "<principalId>",
"Redis__clientId": "<clientId>"
```

**Azure Managed Redis**

```JSON
"Redis__redisHostName": "<cacheName>.<region>.redis.azure.net",
"Redis__principalId": "<principalId>"
```

**Azure Managed Redis**

```JSON
"Redis": "<cacheName>.<region>.redis.azure.net:10000,password=..."
```
**Azure Managed Redis**

Connections using Service Principal Secrets are only available during local development.

```JSON
"Redis__redisHostName": "<cacheName>.<region>.redis.azure.net",
"Redis__principalId": "<principalId>",
"Redis__clientId": "<clientId>"
"Redis__tenantId": "<tenantId>"
"Redis__clientSecret": "<clientSecret>"
```

**Azure Cache for Redis**

```JSON
"Redis__redisHostName": "<cacheName>.redis.cache.windows.net",
"Redis__principalId": "<principalId>",
"Redis__clientId": "<clientId>"
```

**Azure Cache for Redis**

```JSON
"Redis__redisHostName": "<cacheName>.redis.cache.windows.net",
"Redis__principalId": "<principalId>"
```

**Azure Cache for Redis**

```JSON
"Redis": "<cacheName>.redis.cache.windows.net:6380,password=..."
```
**Azure Cache for Redis**

Connections using Service Principal Secrets are only available during local development.

```JSON
"Redis__redisHostName": "<cacheName>.redis.cache.windows.net",
"Redis__principalId": "<principalId>",
"Redis__clientId": "<clientId>"
"Redis__tenantId": "<tenantId>"
"Redis__clientSecret": "<clientSecret>"
```

---

## Related content

- [Introduction to Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview)
- [Overview of Azure functions for Azure Redis](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache)
