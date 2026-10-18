---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr_output_publish/02_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-publish"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Publish output binding for Azure Functions - Attributes

[← Example](<01_Example.md>) · [Configuration →](<03_Configuration.md>) · section 2/4 of [Dapr Publish output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to provide Dapr Publish output binding data using Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-publish](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-publish); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**In-process**

In the [in-process model](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>), use the `DaprPublish` to define a Dapr publish output binding, which supports these parameters:

|function.json property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
| **PubSubName** | The name of the Dapr pub/sub to send the message. | :heavy_check_mark: | :heavy_check_mark: |
| **Topic** | The name of the Dapr topic to send the message. | :heavy_check_mark: | :heavy_check_mark: |
| **Payload** | _Required._ The message being published. | :x: | :heavy_check_mark: |

**Isolated process**

In the [isolated worker model](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>), use the `DaprPublish Output` to define a Dapr publish output binding, which supports these parameters:

|function.json property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
| **PubSubName** | The name of the Dapr pub/sub to send the message. | :heavy_check_mark: | :heavy_check_mark: |
| **Topic** | The name of the Dapr topic to send the message. | :heavy_check_mark: | :heavy_check_mark: |
| **Payload** | _Required._ The message being published. | :x: | :heavy_check_mark: |

---

## Annotations

The `DaprPublishOutput` annotation allows you to have a function access a published message. 

| Element | Description | Can be sent via Attribute | Can be sent via RequestBody |
| --------| ----------- |  :---------------------:  |  :-----------------------:  |
| **pubSubName** | The name of the Dapr pub/sub to send the message. | :heavy_check_mark: | :heavy_check_mark: |
| **topic** | The name of the Dapr topic to send the message. | :heavy_check_mark: | :heavy_check_mark: |
| **payload** | _Required._ The message being published. | :x: | :heavy_check_mark: |
