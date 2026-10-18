---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_host_json/03_blobs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# host.json reference for Azure Functions 2.x and later - blobs

[← applicationInsights](<02_applicationInsights.md>) · [customHandler →](<04_customHandler.md>) · section 3/10 of [host.json reference for Azure Functions 2.x and later](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Describes the various available settings for the Azure Functions host that can be set in the host.json file for the Functions v4 runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configuration settings can be found in [Storage blob triggers and bindings](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob/05_host_json_settings.md#hostjson-settings>).

## console

This setting is a child of [logging](#logging). It controls the console logging when not in debugging mode.

```json
{
    "logging": {
    ...
        "console": {
          "isEnabled": false,
          "DisableColors": true
        },
    ...
    }
}
```

|Property  |Default | Description |
|---------|---------|---------| 
|DisableColors|false| Suppresses log formatting in the container logs on Linux. Set to true if you're seeing unwanted ANSI control characters in the container logs when running on Linux. |
|isEnabled|false|Enables or disables console logging.|

## Azure Cosmos DB

Configuration settings can be found in [Azure Cosmos DB triggers and bindings](<../../05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2/06_host_json_settings.md#hostjson-settings>).
