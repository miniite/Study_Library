---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr_trigger_topic/02_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-trigger-topic"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Topic trigger for Azure Functions - Configuration

[← Example](<01_Example.md>) · [Usage →](<03_Usage.md>) · section 2/3 of [Dapr Topic trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to run Azure Functions as Dapr topic data changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-trigger-topic](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-trigger-topic); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Node.js v4**

The following table explains the binding configuration properties that you set in the code.

|Property | Description| 
|-----------------------|------------|
|**pubsubname** | The name of the Dapr pub/sub component type. |
|**topic** | Name of the topic. |

 
**Node.js v3**

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description| 
|-----------------------|------------|
|**pubsubname** | The name of the Dapr pub/sub component type. |
|**topic** | Name of the topic. |

---

The following table explains the binding configuration properties that you set in the _function.json_ file.

|function.json property | Description|
|-----------------------|------------|
|**pubsubname** | The name of the Dapr pub/sub component type. |
|**topic** | Name of the topic. |

**Python v2**

The following table explains the binding configuration properties for `@dapp.dapr_topic_trigger` that you set in your Python code.

|Property | Description | Can be sent via Attribute | Can be sent via RequestBody |
|---------|-------------|  :---------------------:  |  :-----------------------:  |
|**pub_sub_name** | The name of the Dapr subscription component type. | :heavy_check_mark: | :x: |
|**topic** | The subscription topic. | :heavy_check_mark: | :x: |

**Python v1**

The following table explains the binding configuration properties that you set in the _function.json_ file.

|function.json property | Description | Can be sent via Attribute | Can be sent via RequestBody |
|-----------------------|-------------|  :---------------------:  |  :-----------------------:  |
|**pubsubname** | The name of the Dapr subscription component type. | :heavy_check_mark: | :x: |
|**topic** | Name of the topic. | :heavy_check_mark: | :x: |

See the [Example section](#example) for complete examples.
