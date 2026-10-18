---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr_output/02_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Binding output binding for Azure Functions - Attributes

[← Example](<01_Example.md>) · [Configuration →](<03_Configuration.md>) · section 2/4 of [Dapr Binding output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to provide Dapr Binding output binding data during a function execution in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**In-process**

In the [in-process model](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>), use the `DaprBinding` to define a Dapr binding output binding, which supports these parameters:

| Parameter | Description | Can be sent via Attribute | Can be sent via RequestBody |
| --------- | ----------- |  :---------------------:  |  :-----------------------:  |
| **BindingName** | The name of the Dapr binding. | :heavy_check_mark: | :heavy_check_mark: |
| **Operation** | The configured binding operation. | :heavy_check_mark: | :heavy_check_mark: |
| **Metadata** | The metadata namespace. |  :x: | :heavy_check_mark: |
| **Data** | _Required._ The data for the binding operation. |  :x: | :heavy_check_mark: |

**Isolated process**

In the [isolated worker model](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>), use the `DaprBindingOutput` to define a Dapr binding output binding, which supports these parameters:

| Parameter | Description | Can be sent via Attribute | Can be sent via RequestBody |
| --------- | ----------- |  :---------------------:  |  :-----------------------:  |
| **BindingName** | The name of the Dapr binding. | :heavy_check_mark: | :heavy_check_mark: |
| **Operation** | The configured binding operation. | :heavy_check_mark: | :heavy_check_mark: |
| **Metadata** | The metadata namespace. |  :x: | :heavy_check_mark: |
| **Data** | _Required._ The data for the binding operation. |  :x: | :heavy_check_mark: |

---

## Annotations

The `DaprBindingOutput` annotation allows you to create a function that sends an output binding. 

| Element | Description | Can be sent via Attribute | Can be sent via RequestBody |
| ------- | ----------- |  :---------------------:  |  :-----------------------:  |
| **bindingName** | The name of the Dapr binding. | :heavy_check_mark: | :heavy_check_mark: |
| **output** | The configured binding operation. | :heavy_check_mark: | :heavy_check_mark: |
| **metadata** |The metadata namespace. |  :x: | :heavy_check_mark: |
| **data** | _Required._ The data for the binding operation. |  :x: | :heavy_check_mark: |
