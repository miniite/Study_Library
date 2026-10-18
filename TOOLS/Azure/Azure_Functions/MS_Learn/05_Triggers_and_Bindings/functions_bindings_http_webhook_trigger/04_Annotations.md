---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/04_Annotations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions HTTP trigger - Annotations

[← Decorators](<03_Decorators.md>) · [Configuration →](<05_Configuration.md>) · section 4/21 of [Azure Functions HTTP trigger](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/21)** - Learn how to call an Azure Function via HTTP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the [Java functions runtime library](https://learn.microsoft.com/en-us/java/api/overview/azure/functions/runtime), use the [HttpTrigger](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.httptrigger) annotation, which supports the following settings:

+ [authLevel](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.httptrigger.authlevel)
+ [dataType](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.httptrigger.datatype)
+ [methods](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.httptrigger.methods)
+ [name](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.httptrigger.name)
+ [route](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.httptrigger.route)
