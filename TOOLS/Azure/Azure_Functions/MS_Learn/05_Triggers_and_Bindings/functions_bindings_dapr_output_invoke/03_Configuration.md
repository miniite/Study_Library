---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr_output_invoke/03_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-invoke"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Invoke output binding for Azure Functions - Configuration

[← Attributes](<02_Attributes.md>) · [Usage →](<04_Usage.md>) · section 3/4 of [Dapr Invoke output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to send data to a Dapr Invoke output binding during function execution in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-invoke](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-invoke); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Node.js v4**

The following table explains the binding configuration properties that you set in the code.

|Property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
|**appId** | The app ID of the application involved in the invoke binding. | :heavy_check_mark: | :heavy_check_mark: |
|**methods** | Post or get. | :heavy_check_mark: | :heavy_check_mark: |
| **body** | _Required._ The body of the request. | :x: | :heavy_check_mark: |
 
**Node.js v3**

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
|**appId** | The app ID of the application involved in the invoke binding. | :heavy_check_mark: | :heavy_check_mark: |
|**methodName** | The name of the method variable. | :heavy_check_mark: | :heavy_check_mark: |
|**httpVerb** | Post or get. | :heavy_check_mark: | :heavy_check_mark: |
| **body** | _Required._ The body of the request. | :x: | :heavy_check_mark: |

---

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
|**appId** | The app ID of the application involved in the invoke binding. | :heavy_check_mark: | :heavy_check_mark: |
|**methodName** | The name of the method variable. | :heavy_check_mark: | :heavy_check_mark: |
|**httpVerb** | Post or get. | :heavy_check_mark: | :heavy_check_mark: |
| **body** | _Required._ The body of the request. | :x: | :heavy_check_mark: |

**Python v2**

The following table explains the binding configuration properties for `@dapp.dapr_invoke_output` that you set in your Python code.

|Property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|---------|------------|  :---------------------:  |  :-----------------------:  |
|**app_id** | The app ID of the application involved in the invoke binding. | :heavy_check_mark: | :heavy_check_mark: |
|**method_name** | The name of the method variable. | :heavy_check_mark: | :heavy_check_mark: |
|**http_verb** | Set to `post` or `get`. | :heavy_check_mark: | :heavy_check_mark: |
| **body** | _Required._ The body of the request. | :x: | :heavy_check_mark: |

**Python v1**

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
|**appId** | The app ID of the application involved in the invoke binding. | :heavy_check_mark: | :heavy_check_mark: |
|**methodName** | The name of the method variable. | :heavy_check_mark: | :heavy_check_mark: |
|**httpVerb** | Post or get. | :heavy_check_mark: | :heavy_check_mark: |
| **body** | _Required._ The body of the request. | :x: | :heavy_check_mark: |

---

If properties are defined in both Attributes and `RequestBody`, priority is given to data provided in `RequestBody`.

See the [Example section](#example) for complete examples.
