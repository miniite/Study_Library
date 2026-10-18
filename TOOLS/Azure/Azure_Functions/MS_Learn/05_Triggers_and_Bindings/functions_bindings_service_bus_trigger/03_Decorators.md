---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_service_bus_trigger/03_Decorators"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Service Bus trigger for Azure Functions - Decorators

[← Attributes](<02_Attributes.md>) · [Annotations →](<04_Annotations.md>) · section 3/9 of [Azure Service Bus trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Learn to run an Azure Function when as Azure Service Bus messages are created.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

_Applies only to the Python v2 programming model._

For Python v2 functions defined using a decorator, the following properties on the `service_bus_queue_trigger`:

| Property    | Description |
|-------------|-----------------------------|
| `arg_name` | The name of the variable that represents the queue or topic message in function code. |
| `queue_name` | Name of the queue to monitor. Set only if monitoring a queue, not for a topic. |
| `connection` | The name of an app setting or setting collection that specifies how to connect to Service Bus. See [Connections](#connections). |
| `cardinality` | Set to `"many"` or `func.Cardinality.MANY` to enable batching. If omitted or set to `"one"` or `func.Cardinality.ONE`, a single message is passed to the function. |

For Python functions defined by using *function.json*, see the [Configuration](#configuration) section.
