---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_signalr_service_input"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-signalr-service-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SignalR Service input binding for Azure Functions

**Learn page, split into 6 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-signalr-service-input)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to return a SignalR service endpoint URL and access token in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-signalr-service-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-signalr-service-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before a client can connect to Azure SignalR Service, it must retrieve the service endpoint URL and a valid access token. The *SignalRConnectionInfo* input binding produces the SignalR Service endpoint URL and a valid token that are used to connect to the service. The token is time-limited and can be used to authenticate a specific user to a connection. Therefore, you shouldn't cache the token or share it between clients. Usually you use *SignalRConnectionInfo* with HTTP trigger for clients to retrieve the connection information.

For more information on how to use this binding to create a "negotiate" function that is compatible with a SignalR client SDK, see [Azure Functions development and configuration with Azure SignalR Service](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-signalr/signalr-concept-serverless-development-config).

When not explicitly declared, assume that examples are using the default connection setting value of `AzureSignalRConnectionString`. For information on setup and configuration details, see the [overview](<../functions_bindings_signalr_service/_index.md>).

## Sections (read in order)

1. [Example](<01_Example.md>)
2. [Attributes](<02_Attributes.md>)
3. [Annotations](<03_Annotations.md>)
4. [Annotations](<04_Annotations.md>)
5. [Configuration](<05_Configuration.md>)
6. [Usage](<06_Usage.md>)
