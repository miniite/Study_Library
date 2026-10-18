---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/02_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions HTTP trigger - Attributes

[← Example](<01_Example.md>) · [Decorators →](<03_Decorators.md>) · section 2/21 of [Azure Functions HTTP trigger](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/21)** - Learn how to call an Azure Function via HTTP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Both the [isolated worker model](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) and the [in-process model](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) use the `HttpTriggerAttribute` to define the trigger binding. C# script instead uses a function.json configuration file as described in the [C# scripting guide](<../../04_Languages_and_Development/functions_reference_csharp/_index.md>).

**Isolated worker model**

In [isolated worker model](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) function apps, the `HttpTriggerAttribute` supports the following parameters:

| Parameters | Description|
|---------|----------------------|
|  **AuthLevel** | Determines what keys, if any, need to be present on the request in order to invoke the function. For supported values, see [Authorization level](#http-auth).  |
| **Methods** | An array of the HTTP methods to which the function  responds. If not specified, the function responds to all HTTP methods. See [customize the HTTP endpoint](#customize-the-http-endpoint). |
| **Route** | Defines the route template, controlling to which request URLs your function responds. The default value if none is provided is `<functionname>`. For more information, see [customize the HTTP endpoint](#customize-the-http-endpoint). |

**In-process model**

In [in-process functions](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>), the `HttpTriggerAttribute` supports the following parameters:

| Parameters | Description|
|---------|----------------------|
|  **AuthLevel** | Determines what keys, if any, need to be present on the request in order to invoke the function. For supported values, see [Authorization level](#http-auth).  |
| **Methods** | An array of the HTTP methods to which the function  responds. If not specified, the function responds to all HTTP methods. See [customize the HTTP endpoint](#customize-the-http-endpoint). |
| **Route** | Defines the route template, controlling to which request URLs your function responds. The default value if none is provided is `<functionname>`. For more information, see [customize the HTTP endpoint](#customize-the-http-endpoint). |

---
