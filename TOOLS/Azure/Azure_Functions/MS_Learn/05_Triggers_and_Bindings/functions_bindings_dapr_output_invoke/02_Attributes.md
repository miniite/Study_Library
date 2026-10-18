---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr_output_invoke/02_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-invoke"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Invoke output binding for Azure Functions - Attributes

[← Example](<01_Example.md>) · [Configuration →](<03_Configuration.md>) · section 2/4 of [Dapr Invoke output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to send data to a Dapr Invoke output binding during function execution in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-invoke](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-invoke); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**In-process**

In the [in-process model](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>), use the `DaprInvoke` attribute to define a Dapr invoke output binding, which supports these parameters:

| Parameter | Description | Can be sent via Attribute | Can be sent via RequestBody |
| --------- | ----------- |  :---------------------:  |  :-----------------------:  |
| **AppId** | The Dapr app ID to invoke. | :heavy_check_mark: | :heavy_check_mark: |
| **MethodName** | The method name of the app to invoke. | :heavy_check_mark: | :heavy_check_mark: |
| **HttpVerb** | _Optional._ HTTP verb to use of the app to invoke. Default is `POST`. | :heavy_check_mark: | :heavy_check_mark: |
| **Body** | _Required._ The body of the request. | :x: | :heavy_check_mark: |

**Isolated process**

In the [isolated worker model](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>), use the `DaprInvokeOutput` attribute to define a Dapr invoke output binding, which supports these parameters:

| Parameter | Description | Can be sent via Attribute | Can be sent via RequestBody | 
| --------- | ----------- |  :---------------------:  |  :-----------------------:  | 
| **AppId** | The Dapr app ID to invoke. | :heavy_check_mark: | :heavy_check_mark: |
| **MethodName** | The method name of the app to invoke. | :heavy_check_mark: | :heavy_check_mark: |
| **HttpVerb** | _Optional._ HTTP verb to use of the app to invoke. Default is `POST`. | :heavy_check_mark: | :heavy_check_mark: |
| **Body** | _Required._ The body of the request. | :x: | :heavy_check_mark: |

---

## Annotations

The `DaprInvokeOutput` annotation allows you to have your function invoke and listen to an output binding. 

| Element | Description | Can be sent via Attribute | Can be sent via RequestBody | 
| ------- | ----------- |  :---------------------:  |  :-----------------------:  | 
| **appId** | The app ID of the application involved in the invoke binding. | :heavy_check_mark: | :heavy_check_mark: |
| **methodName** | The name of the method variable. | :heavy_check_mark: | :heavy_check_mark: |
| **httpVerb** | Post or get. | :heavy_check_mark: | :heavy_check_mark: |
| **body** | _Required._ The body of the request. | :x: | :heavy_check_mark: |
