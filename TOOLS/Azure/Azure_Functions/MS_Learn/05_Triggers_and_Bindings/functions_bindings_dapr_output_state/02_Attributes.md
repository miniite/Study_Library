---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr_output_state/02_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-state"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr State output binding for Azure Functions - Attributes

[← Example](<01_Example.md>) · [Configuration →](<03_Configuration.md>) · section 2/4 of [Dapr State output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to provide Dapr State output binding data during a function execution in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-state](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-state); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**In-process**

In the [in-process model](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>), use the `DaprState` to define a Dapr state output binding, which supports these parameters:

| Parameter | Description | Can be sent via Attribute | Can be sent via RequestBody |
| --------- | ----------- |  :---------------------:  |  :-----------------------:  |
| **StateStore** | The name of the state store to save state. | :heavy_check_mark: | :x: |
| **Key** | The name of the key to save state within the state store. | :heavy_check_mark: | :heavy_check_mark: | 
| **Value** | _Required._ The value being stored. | :x: | :heavy_check_mark: |

**Isolated process**

In the [isolated worker model](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>), use the `DaprStateOutput` to define a Dapr state output binding, which supports these parameters:

| Parameter | Description | Can be sent via Attribute | Can be sent via RequestBody |
| --------- | ----------- |  :---------------------:  |  :-----------------------:  |
| **StateStore** | The name of the state store to save state. | :heavy_check_mark: | :x: |
| **Key** | The name of the key to save state within the state store. | :heavy_check_mark: | :heavy_check_mark: | 
| **Value** | _Required._ The value being stored. | :x: | :heavy_check_mark: |

## Annotations

The `DaprStateOutput` annotation allows you to function access a state store. 

| Element | Description | Can be sent via Attribute | Can be sent via RequestBody |
| ------- | ----------- |  :---------------------:  |  :-----------------------:  |
| **stateStore** | The name of the state store to save state. | :heavy_check_mark: | :x: |
| **key** | The name of the key to save state within the state store. | :heavy_check_mark: | :heavy_check_mark: |
| **value** | _Required._ The value being stored. | :x: | :heavy_check_mark: |
