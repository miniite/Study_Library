---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_host_json_v1/02_DocumentDB"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json-v1"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# host.json reference for Azure Functions 1.x - DocumentDB

[← Sample host.json file](<01_Sample_host_json_file.md>) · [healthMonitor →](<03_healthMonitor.md>) · section 2/8 of [host.json reference for Azure Functions 1.x](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Reference documentation for the Azure Functions host.json file with the v1 runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json-v1](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json-v1); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configuration settings for the [Azure Cosmos DB trigger and bindings](<../../05_Triggers_and_Bindings/functions_bindings_cosmosdb/_index.md>).

```json
{
    "documentDB": {
        "connectionMode": "Gateway",
        "protocol": "Https",
        "leaseOptions": {
            "leasePrefix": "prefix1"
        }
    }
}
```

|Property  |Default | Description |
|---------|---------|---------|
|GatewayMode|Gateway|The connection mode used by the function when connecting to the Azure Cosmos DB service. Options are `Direct` and `Gateway`|
|Protocol|Https|The connection protocol used by the function when connection to the Azure Cosmos DB service.  Read [here for an explanation of both modes](https://learn.microsoft.com/en-us/azure/cosmos-db/performance-tips#networking)|
|leasePrefix|n/a|Lease prefix to use across all functions in an app.|

## durableTask

Configuration settings for [Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/durable-functions-overview).

In Azure Functions runtime 1.x, the `durableTask` section is at the root of the *host.json* file. The available settings depend on the version of the Durable Functions extension. For the current configuration reference, see [Durable Functions host.json settings](https://learn.microsoft.com/en-us/azure/azure-functions/durable-functions-bindings#hostjson-settings).

## eventHub

Configuration settings for [Event Hub triggers and bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs#hostjson-settings).

## functions

A list of functions that the job host runs. An empty array means run all functions. Intended for use only when [running locally](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local). In function apps in Azure, you should instead follow the steps in [How to disable functions in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/disable-function) to disable specific functions rather than using this setting.

```json
{
    "functions": [ "QueueProcessor", "GitHubWebHook" ]
}
```

## functionTimeout

Indicates the timeout duration for all functions. In a serverless Consumption plan, the valid range is from 1 second to 10 minutes, and the default value is 5 minutes. In an App Service plan, there is no overall limit and the default is _null_, which indicates no timeout.

```json
{
    "functionTimeout": "00:05:00"
}
```
