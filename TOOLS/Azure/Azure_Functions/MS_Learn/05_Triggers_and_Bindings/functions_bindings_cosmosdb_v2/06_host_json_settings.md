---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2/06_host_json_settings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB trigger and bindings for Azure Functions overview - host.json settings

[← SDK Binding Types](<05_SDK_Binding_Types.md>) · [overview ↑](<_index.md>) · section 6/6 of [Azure Cosmos DB trigger and bindings for Azure Functions overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Understand how to use Azure Cosmos DB triggers and bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes the configuration settings available for this binding in version 2.x and later. Settings in the host.json file apply to all functions in a function app instance. For more information about function app configuration settings, see [host.json reference for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-host-json).

**Extension 4.x+**

```json
{
    "version": "2.0",
    "extensions": {
        "cosmosDB": {
            "connectionMode": "Gateway",
            "userAgentSuffix": "MyDesiredUserAgentStamp"
        }
    }
}
```

|Property  |Default |Description |
|----------|--------|------------|
|**connectionMode**|`Gateway`|The connection mode used by the function when connecting to the Azure Cosmos DB service. Options: `Direct` connects directly to backend replicas over TCP and can provide lower latency, and `Gateway` routes requests through a front-end gateway over HTTPS. For more information, see [Azure Cosmos DB SDK connection modes](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/sdk-connection-modes).|
|**userAgentSuffix**| n/a | Adds the specified string value to all requests made by the trigger or binding to the service. This makes it easier for you to track the activity in Azure Monitor, based on a specific function app and filtering by `User Agent`. |

**Extension 3.x**

```json
{
    "version": "2.0",
    "extensions": {
        "cosmosDB": {
            "connectionMode": "Gateway",
            "protocol": "Https",
            "leaseOptions": {
                "leasePrefix": "prefix1"
            }
        }
    }
}
```

|Property  |Default |Description |
|----------|--------|------------|
|**connectionMode**|`Gateway`|The connection mode used by the function when connecting to the Azure Cosmos DB service. Options: `Direct` connects directly to backend replicas over TCP and can provide lower latency, and `Gateway` routes requests through a front-end gateway over HTTPS. For more information, see [Azure Cosmos DB SDK connection modes](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/sdk-connection-modes).|
|**protocol**|`Https`|The connection protocol used by the function when connection to the Azure Cosmos DB service. Read [here for an explanation of both modes](https://learn.microsoft.com/en-us/azure/cosmos-db/performance-tips#networking). |
|**leasePrefix**|n/a|Lease prefix to use across all functions in an app. |

---

## Next steps

- [Run a function when an Azure Cosmos DB document is created or modified (Trigger)](<../functions_bindings_cosmosdb_v2_trigger/_index.md>)
- [Read an Azure Cosmos DB document (Input binding)](<../functions_bindings_cosmosdb_v2_input/_index.md>)
- [Save changes to an Azure Cosmos DB document (Output binding)](<../functions_bindings_cosmosdb_v2_output/_index.md>)

[extension bundle]: ./extension-bundles.md
[Update your extensions]: ./functions-bindings-register.md

[C# scripting]: ./functions-reference-csharp.md
