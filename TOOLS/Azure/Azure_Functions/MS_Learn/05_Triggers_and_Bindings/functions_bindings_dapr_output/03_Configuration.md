---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr_output/03_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Binding output binding for Azure Functions - Configuration

[← Attributes](<02_Attributes.md>) · [Usage →](<04_Usage.md>) · section 3/4 of [Dapr Binding output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to provide Dapr Binding output binding data during a function execution in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Node.js v4**

The following table explains the binding configuration properties that you set in the code.

|Property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
|**bindingName** | The name of the binding. | :heavy_check_mark: | :heavy_check_mark: |
|**operation** | The binding operation. | :heavy_check_mark: | :heavy_check_mark: |
| **metadata** | The metadata namespace. |  :x: | :heavy_check_mark: |
| **data** | _Required._ The data for the binding operation. |  :x: | :heavy_check_mark: |

 
**Node.js v3**

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
|**bindingName** | The name of the binding. | :heavy_check_mark: | :heavy_check_mark: |
|**operation** | The binding operation. | :heavy_check_mark: | :heavy_check_mark: |
| **metadata** | The metadata namespace. |  :x: | :heavy_check_mark: |
| **data** | _Required._ The data for the binding operation. |  :x: | :heavy_check_mark: |

---

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
|**bindingName** | The name of the binding. | :heavy_check_mark: | :heavy_check_mark: |
|**operation** | The binding operation. | :heavy_check_mark: | :heavy_check_mark: |
| **metadata** | The metadata namespace. |  :x: | :heavy_check_mark: |
| **data** | _Required._ The data for the binding operation. |  :x: | :heavy_check_mark: |

**Python v2**

The following table explains the binding configuration properties for `@dapp.dapr_binding_output` that you set in your Python code.

|Property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|---------|------------|  :---------------------:  |  :-----------------------:  |
|**binding_name** | The name of the binding event. | :heavy_check_mark: | :heavy_check_mark: |
|**operation** | The binding operation name/identifier. | :heavy_check_mark: | :heavy_check_mark: |
| **metadata** | The metadata namespace. |  :x: | :heavy_check_mark: |
| **data** | _Required._ The data for the binding operation. |  :x: | :heavy_check_mark: |

**Python v1**

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
|**bindingName** | The name of the binding. | :heavy_check_mark: | :heavy_check_mark: |
|**operation** | The binding operation. | :heavy_check_mark: | :heavy_check_mark: |
| **metadata** | The metadata namespace. |  :x: | :heavy_check_mark: |
| **data** | _Required._ The data for the binding operation. |  :x: | :heavy_check_mark: |

---

If properties are defined in both Attributes and `RequestBody`, priority is given to data provided in `RequestBody`.

See the [Example section](#example) for complete examples.
