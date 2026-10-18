---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr_output_state/03_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-state"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr State output binding for Azure Functions - Configuration

[← Attributes](<02_Attributes.md>) · [Usage →](<04_Usage.md>) · section 3/4 of [Dapr State output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to provide Dapr State output binding data during a function execution in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-state](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-state); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Node.js v4**

The following table explains the binding configuration properties that you set in the code.

|Property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
| **stateStore** | The name of the state store to save state. | :heavy_check_mark: | :x: |
| **key** | The name of the key to save state within the state store. | :heavy_check_mark: | :heavy_check_mark: |
| **value** | _Required._ The value being stored. | :x: | :heavy_check_mark: |

 
**Node.js v3**

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
| **stateStore** | The name of the state store to save state. | :heavy_check_mark: | :x: |
| **key** | The name of the key to save state within the state store. | :heavy_check_mark: | :heavy_check_mark: |
| **value** | _Required._ The value being stored. | :x: | :heavy_check_mark: |

---

The following table explains the binding configuration properties that you set in the _function.json_ file.

|function.json property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
| **stateStore** | The name of the state store to save state. | :heavy_check_mark: | :x: |
| **key** | The name of the key to save state within the state store. | :heavy_check_mark: | :heavy_check_mark: |
| **value** | _Required._ The value being stored. | :x: | :heavy_check_mark: |

**Python v2**

The following table explains the binding configuration properties for `@dapp.dapr_state_output` that you set in your Python code.

|Property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|---------|------------|  :---------------------:  |  :-----------------------:  |
| **stateStore** | The name of the state store to save state. | :heavy_check_mark: | :x: |
| **key** | The name of the key to save state within the state store. | :heavy_check_mark: | :heavy_check_mark: |
| **value** | _Required._ The value being stored. | :x: | :heavy_check_mark: |

**Python v1**

The following table explains the binding configuration properties that you set in the _function.json_ file.

|function.json property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
| **stateStore** | The name of the state store to save state. | :heavy_check_mark: | :x: |
| **key** | The name of the key to save state within the state store. | :heavy_check_mark: | :heavy_check_mark: |
| **value** | _Required._ The value being stored. | :x: | :heavy_check_mark: |

---

If properties are defined in both Attributes and `RequestBody`, priority is given to data provided in `RequestBody`.

See the [Example section](#example) for complete examples.
