---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_host_json/04_customHandler"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# host.json reference for Azure Functions 2.x and later - customHandler

[← blobs](<03_blobs.md>) · [extensionBundle →](<05_extensionBundle.md>) · section 4/10 of [host.json reference for Azure Functions 2.x and later](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Describes the various available settings for the Azure Functions host that can be set in the host.json file for the Functions v4 runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configuration settings for a custom handler. For more information, see [Azure Functions custom handlers](<../../04_Languages_and_Development/functions_custom_handlers/02_Application_structure.md#configuration>).

```json
"customHandler": {
  "description": {
    "defaultExecutablePath": "server",
    "workingDirectory": "handler",
    "arguments": [ "--port", "%FUNCTIONS_CUSTOMHANDLER_PORT%" ]
  },
  "enableForwardingHttpRequest": false
}
```

|Property | Default | Description |
| --------- | --------- | --------- |
| defaultExecutablePath | n/a | The executable to start as the custom handler process. It's a required setting when using custom handlers and its value is relative to the function app root. |
| workingDirectory | *function app root* | The working directory in which to start the custom handler process. It's an optional setting and its value is relative to the function app root. |
| arguments | n/a | An array of command line arguments to pass to the custom handler process. |
| enableForwardingHttpRequest | false | If set, all functions that consist of only an HTTP trigger and HTTP output is forwarded the original HTTP request instead of the custom handler [request payload](<../../04_Languages_and_Development/functions_custom_handlers/02_Application_structure.md#request-payload>). |

## durableTask

Configuration setting can be found in [Durable Functions settings in host.json](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/durable-functions/durable-functions-host-json-settings).

## concurrency

Enables dynamic concurrency for specific bindings in your function app. For more information, see [Dynamic concurrency](<../../05_Triggers_and_Bindings/functions_concurrency/05_Dynamic_concurrency.md#dynamic-concurrency>). 

```json
    { 
        "concurrency": { 
            "dynamicConcurrencyEnabled": true, 
            "snapshotPersistenceEnabled": true 
        } 
    } 
```

|Property | Default | Description |
| --------- | --------- | --------- |
| dynamicConcurrencyEnabled | false | Enables dynamic concurrency behaviors for all triggers supported by this feature, which is off by default. |
| snapshotPersistenceEnabled | true | Learned concurrency values are periodically persisted to storage so new instances start from those values instead of starting from 1 and having to redo the learning. |

## eventHub

Configuration settings can be found in [Event Hub triggers and bindings](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs/_index.md>).

## extensions

Property that returns an object that contains all of the binding-specific settings, such as [http](#http) and [eventHub](#eventhub).
