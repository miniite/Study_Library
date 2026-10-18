---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_hubs/01_Install_extension"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Event Hubs trigger and bindings for Azure Functions - Install extension

[← overview](<_index.md>) · [Install bundle →](<02_Install_bundle.md>) · section 1/6 of [Azure Event Hubs trigger and bindings for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn to use Azure Event Hubs trigger and bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The extension NuGet package you install depends on the C# mode you're using in your function app: 

**Isolated worker model**

Functions execute in an isolated C# worker process. To learn more, see [Guide for running C# Azure Functions in an isolated worker process](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide).

**In-process model**

> **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

Functions execute in the same process as the Functions host. To learn more, see [Develop C# class library functions using Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library).

In a variation of this model, Functions can be run using [C# scripting], which is supported primarily for C# portal editing. To update existing binding extensions for C# script apps running in the portal without having to republish your function app, see [Update your extensions].

---

The functionality of the extension varies depending on the extension version:

**Extension v6.x+**

_This section describes using a [class library](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library). For [C# scripting], you would need to instead [install the extension bundle][Update your extensions], version 4.x._

This version introduces the ability to [connect using an identity instead of a secret](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections#define-connections). For a tutorial on configuring your function apps with managed identities, see the [creating a function app with identity-based connections tutorial](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-identity-based-connections-tutorial).

This version uses the newer Event Hubs binding type [Azure.Messaging.EventHubs.EventData](https://learn.microsoft.com/en-us/dotnet/api/azure.messaging.eventhubs.eventdata).

This extension version is available by installing the [NuGet package], version 6.x.

**Extension v5.x**

_This section describes using a [class library](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library). For [C# scripting], you would need to instead [install the extension bundle][Update your extensions], version 3.x or later._

This version introduces the ability to [connect using an identity instead of a secret](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections#define-connections). For a tutorial on configuring your function apps with managed identities, see the [creating a function app with identity-based connections tutorial](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-identity-based-connections-tutorial).

This version uses the newer Event Hubs binding type [Azure.Messaging.EventHubs.EventData](https://learn.microsoft.com/en-us/dotnet/api/azure.messaging.eventhubs.eventdata).

This extension version is available by installing the [NuGet package], version 5.x.

**Extension v3.x+**

_This section describes using a [class library](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library). For [C# scripting], you would need to instead [install the extension bundle][Update your extensions], version 2.x._

Supports the original Event Hubs binding parameter type of [Microsoft.Azure.EventHubs.EventData](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.eventhubs.eventdata).

Add the extension to your project by installing the [NuGet package], version 3.x or 4.x.

**Extension v6.x+**

This version introduces the ability to [connect using an identity instead of a secret](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections#define-connections). For a tutorial on configuring your function apps with managed identities, see the [creating a function app with identity-based connections tutorial](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-identity-based-connections-tutorial).

This version supports configuration of triggers and bindings through [Aspire integration](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/aspire-integration#connection-configuration-with-aspire).

Add the extension to your project by installing the [NuGet package](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.EventHubs), version 6.x.

**Extension v5.x**

This version introduces the ability to [connect using an identity instead of a secret](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections#define-connections). For a tutorial on configuring your function apps with managed identities, see the [creating a function app with identity-based connections tutorial](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-identity-based-connections-tutorial).

This version supports configuration of triggers and bindings through [Aspire integration](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/aspire-integration#connection-configuration-with-aspire).

Add the extension to your project by installing the [NuGet package](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.EventHubs), version 5.x.

**Extension v3.x+**

Add the extension to your project by installing the [NuGet package](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.EventHubs), version 4.x.

---
