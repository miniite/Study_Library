---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/03_Decorators"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions HTTP trigger - Decorators

[← Attributes](<02_Attributes.md>) · [Annotations →](<04_Annotations.md>) · section 3/21 of [Azure Functions HTTP trigger](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/21)** - Learn how to call an Azure Function via HTTP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

_Applies only to the Python v2 programming model._

For Python v2 functions defined using a decorator, the following properties for a trigger are defined in the `route` decorator, which adds HttpTrigger and HttpOutput binding:

| Property    | Description |
|-------------|-----------------------------|
| `route` | Route for the http endpoint. If None, it will be set to function name if present or user-defined python function name. |
| `trigger_arg_name` | Argument name for HttpRequest. The default value is 'req'. |
| `binding_arg_name` | Argument name for HttpResponse. The default value is '$return'. |
| `methods` | A tuple of the HTTP methods to which the function responds. |
| `auth_level` | Determines what keys, if any, need to be present on the request in order to invoke the function. |

For Python functions defined by using *function.json*, see the [Configuration](#configuration) section.
