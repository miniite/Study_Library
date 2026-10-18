---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions HTTP trigger

**Learn page, split into 21 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to call an Azure Function via HTTP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The HTTP trigger lets you invoke a function with an HTTP request. You can use an HTTP trigger to build serverless APIs and respond to webhooks.

The default return value for an HTTP-triggered function is `HTTP 204 No Content` with an empty body.

To modify the HTTP response, configure an [output binding](<../functions_bindings_http_webhook_output.md>).

For more information about HTTP bindings, see the [overview](<../functions_bindings_http_webhook.md>) and [output binding reference](<../functions_bindings_http_webhook_output.md>).

> **Tip**
>
> If you plan to use the HTTP or WebHook bindings, plan to avoid port exhaustion that can be caused by improper instantiation of `HttpClient`. For more information, see [How to manage connections in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections).

> **Important**
> This article uses tabs to support multiple versions of the Node.js programming model. The v4 model is generally available and is designed to have a more flexible and intuitive experience for JavaScript and TypeScript developers. For more details about how the v4 model works, refer to the [Azure Functions Node.js developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node). To learn more about the differences between v3 and v4, refer to the [migration guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-node-upgrade-v4).
Azure Functions supports two programming models for Python. The way that you define your bindings depends on your chosen programming model.

**v2**
The Python v2 programming model lets you define bindings using decorators directly in your Python function code. For more information, see the [Python developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python#programming-model).

**v1**
The Python v1 programming model requires you to define bindings in a separate *function.json* file in the function folder. For more information, see the [Python developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python#programming-model).

---

This article supports both programming models.

## Sections (read in order)

1. [Example](<01_Example.md>)
2. [Attributes](<02_Attributes.md>)
3. [Decorators](<03_Decorators.md>)
4. [Annotations](<04_Annotations.md>)
5. [Configuration](<05_Configuration.md>)
6. [Usage](<06_Usage.md>)
7. [Usage - Payload](<07_Usage_Payload.md>)
8. [Usage - Customize the HTTP endpoint](<08_Usage_Customize_the_HTTP_endpoint.md>)
9. [Usage - Using route parameters](<09_Usage_Using_route_parameters.md>)
10. [Usage - HTTP streams](<10_Usage_HTTP_streams.md>)
11. [Usage - HTTP streams](<11_Usage_HTTP_streams.md>)
12. [Usage - Prerequisites](<12_Usage_Prerequisites.md>)
13. [Usage - Enable HTTP streams](<13_Usage_Enable_HTTP_streams.md>)
14. [Usage - HTTP streams examples](<14_Usage_HTTP_streams_examples.md>)
15. [Usage - Calling HTTP streams](<15_Usage_Calling_HTTP_streams.md>)
16. [Usage - Working with client identities](<16_Usage_Working_with_client_identiti.md>)
17. [Usage - Authorization level](<17_Usage_Authorization_level.md>)
18. [Usage - Function access keys](<18_Usage_Function_access_keys.md>)
19. [Usage - Access key authorization](<19_Usage_Access_key_authorization.md>)
20. [Invoke HTTP triggers](<20_Invoke_HTTP_triggers.md>)
21. [Content types](<21_Content_types.md>)
