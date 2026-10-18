---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr_output_publish/03_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-publish"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Publish output binding for Azure Functions - Configuration

[← Attributes](<02_Attributes.md>) · [Usage →](<04_Usage.md>) · section 3/4 of [Dapr Publish output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to provide Dapr Publish output binding data using Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-publish](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-publish); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Node.js v4**

The following table explains the binding configuration properties that you set in the code.

|Property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
|**pubsubname** | The name of the publisher component service. | :heavy_check_mark: | :heavy_check_mark: |
|**topic** | The name/identifier of the publisher topic. | :heavy_check_mark: | :heavy_check_mark: |
| **payload** | _Required._ The message being published. | :x: | :heavy_check_mark: |
 
**Node.js v3**

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
|**pubsubname** | The name of the publisher component service. | :heavy_check_mark: | :heavy_check_mark: |
|**topic** | The name/identifier of the publisher topic. | :heavy_check_mark: | :heavy_check_mark: |
| **payload** | _Required._ The message being published. | :x: | :heavy_check_mark: |

---

The following table explains the binding configuration properties that you set in the _function.json_ file.

|function.json property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
|**pubsubname** | The name of the publisher component service. | :heavy_check_mark: | :heavy_check_mark: |
|**topic** | The name/identifier of the publisher topic. | :heavy_check_mark: | :heavy_check_mark: |
| **payload** | _Required._ The message being published. | :x: | :heavy_check_mark: |

**Python v2**

The following table explains the binding configuration properties for `@dapp.dapr_publish_output` that you set in your Python code.

|Property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|---------|------------|  :---------------------:  |  :-----------------------:  |
|**pub_sub_name** | The name of the publisher event. | :heavy_check_mark: | :heavy_check_mark: |
|**topic** | The publisher topic name/identifier. | :heavy_check_mark: | :heavy_check_mark: |
| **payload** | _Required._ The message being published. | :x: | :heavy_check_mark: |

**Python v1**

The following table explains the binding configuration properties that you set in the _function.json_ file.

|function.json property | Description| Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|------------|  :---------------------:  |  :-----------------------:  |
|**pubsubname** | The name of the publisher component service. | :heavy_check_mark: | :heavy_check_mark: |
|**topic** | The name/identifier of the publisher topic. | :heavy_check_mark: | :heavy_check_mark: |
| **payload** | _Required._ The message being published. | :x: | :heavy_check_mark: |

---

If properties are defined in both Attributes and `RequestBody`, priority is given to data provided in `RequestBody`.

See the [Example section](#example) for complete examples.
