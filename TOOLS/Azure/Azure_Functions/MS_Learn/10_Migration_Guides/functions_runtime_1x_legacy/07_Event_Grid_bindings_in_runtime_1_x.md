---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/functions_runtime_1x_legacy/07_Event_Grid_bindings_in_runtime_1_x"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions runtime 1.x legacy reference - Event Grid bindings in runtime 1.x

[← Event Hubs bindings in runtime 1.x](<06_Event_Hubs_bindings_in_runtime_1_x.md>) · [Service Bus bindings in runtime 1.x →](<08_Service_Bus_bindings_in_runtime_1.md>) · section 7/10 of [Azure Functions runtime 1.x legacy reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Review historical behavior and reference resources for apps that use the retired Azure Functions runtime 1.x.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy](https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Event Grid extension versions earlier than 3.x don't support the [CloudEvents schema](https://learn.microsoft.com/en-us/azure/event-grid/cloudevents-schema#azure-functions). To consume this schema, use an HTTP trigger or migrate to runtime 4.x and Event Grid extension 3.x.

The Event Grid output binding is only available for runtime 2.x and later.

### Binding types

The runtime 1.x extension supports the following parameter types. It doesn't support the CloudEvents schema, which requires Event Grid extension 3.x.

| Binding | Parameter types |
| - | - |
| Event Grid trigger | `Newtonsoft.Json.Linq.JObject`<br/>`string` |

### Trigger usage

In-process C# class library functions support the following Event Grid trigger types:

- `Newtonsoft.Json.Linq.JObject`
- `System.String`

### Webhook endpoint and system key

The hosted webhook endpoint for a runtime 1.x Event Grid trigger uses the following URL pattern:

```http
https://{functionappname}.azurewebsites.net/admin/extensions/EventGridExtensionConfig?functionName={functionname}&code={systemkey}
```

To get the Event Grid system key from the administrator API, use the function app master key in the following request:

```http
https://{functionappname}.azurewebsites.net/admin/host/systemkeys/eventgridextensionconfig_extension?code={masterkey}
```

For local testing, the Event Grid trigger endpoint uses the following URL pattern:

```http
http://localhost:7071/admin/extensions/EventGridExtensionConfig?functionName={FUNCTION_NAME}
```
