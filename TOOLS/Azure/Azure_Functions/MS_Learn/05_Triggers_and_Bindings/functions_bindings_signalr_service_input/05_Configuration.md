---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_signalr_service_input/05_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-signalr-service-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SignalR Service input binding for Azure Functions - Configuration

[← Annotations](<04_Annotations.md>) · [Usage →](<06_Usage.md>) · section 5/6 of [SignalR Service input binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn to return a SignalR service endpoint URL and access token in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-signalr-service-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-signalr-service-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table explains the binding configuration properties that you set in the *function.json* file.

|function.json property | Description|
|---------|--------|
|**type**|  Must be set to `signalRConnectionInfo`.|
|**direction**|  Must be set to `in`.|
|**hubName**| Required. The hub name.  |
|**connectionStringSetting**| The name of the app setting or settings collection that contains the SignalR Service connection string, which defaults to `AzureSignalRConnectionString`. |
|**userId**| Optional. The user identifier of a SignalR connection. You can use a [binding expression](#binding-expressions-for-http-trigger) to bind the value to an HTTP request header or query.  |
|**idToken**| Optional. A JWT whose claims will be added to the user claims. It should be used together with **claimTypeList**. You can use a [binding expression](#binding-expressions-for-http-trigger) to bind the value to an HTTP request header or query. |
|**claimTypeList**| Optional. A list of claim types, which filter the claims in **idToken** . |

> [!Warning]
> For the simplicity, we omit the authentication and authorization parts in this sample. As a result, this endpoint is publicly accessible without any restrictions. To ensure the security of your negotiation endpoint, you should implement appropriate authentication and authorization mechanisms based on your specific requirements. For guidance on protecting your HTTP endpoints, see the following articles: 
> * [Secure HTTP endpoints](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-functions/security-concepts#secure-http-endpoints).
> * [Authentication and authorization in Azure App Service and Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-authentication-authorization)
