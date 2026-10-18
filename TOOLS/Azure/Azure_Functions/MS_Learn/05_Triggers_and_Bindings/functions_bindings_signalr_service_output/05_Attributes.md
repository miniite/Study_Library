---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_signalr_service_output/05_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-signalr-service-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SignalR Service output binding for Azure Functions - Attributes

[← Example - Group management](<04_Example_Group_management.md>) · [Configuration →](<06_Configuration.md>) · section 5/7 of [SignalR Service output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn about the SignalR Service output binding for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-signalr-service-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-signalr-service-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Both [in-process](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) and [isolated worker process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) C# libraries use attribute to define the function. C# script instead uses a [function.json configuration file](#configuration).

**Isolated worker model**

The following table explains the properties of the `SignalROutput` attribute.

| Attribute property |Description|
|---------|----------------------|
|**HubName**| This value must be set to the name of the SignalR hub for which the connection information is generated.|
|**ConnectionStringSetting**| The name of the app setting or settings collection that contains the SignalR Service connection string, which defaults to `AzureSignalRConnectionString`. |
**In-process model**

The following table explains the properties of the `SignalR` output attribute.

| Attribute property |Description|
|---------|----------------------|
|**HubName**| This value must be set to the name of the SignalR hub for which the connection information is generated.|
|**ConnectionStringSetting**| The name of the app setting or settings collection that contains the SignalR Service connection string, which defaults to `AzureSignalRConnectionString`. |

---

## Annotations

The following table explains the supported settings for the `SignalROutput` annotation.

|Setting | Description|
|---------|--------|
|**name**| Variable name used in function code for connection info object. |
|**hubName**|This value must be set to the name of the SignalR hub for which the connection information is generated.|
|**connectionStringSetting**|The name of the app setting or settings collection that contains the SignalR Service connection string, which defaults to `AzureSignalRConnectionString`. |
