---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_connectors_overview/01_How_connectors_enhance_Functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-connectors-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use managed connectors in Azure Functions - How connectors enhance Functions

[← overview](<_index.md>) · [When to use connectors →](<02_When_to_use_connectors.md>) · section 1/8 of [Use managed connectors in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how Azure Functions integrates with Azure Connector Namespace so that you can create managed connectors to interact with services like Office 365, Teams, and SharePoint and respond to events in these services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-connectors-overview](https://learn.microsoft.com/en-us/azure/azure-functions/functions-connectors-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A connector namespace adds two capabilities to the Functions programming model:

- **Connector triggers**  
  A function runs when an event occurs in an external service, such as a new email in Microsoft 365, a file added to SharePoint, or a message posted to Teams. The runtime exposes a `connectorTrigger` binding that receives webhook callbacks from the connector namespace.
- **Connector SDK actions**  
  Your function code calls connector operations through SDK clients. The SDK covers managed connectors such as Microsoft 365 Outlook, Microsoft 365 Users, Teams, SharePoint, and OneDrive. Managed connectors that don't yet have SDK models are callable as HTTP endpoints.

You can use managed connectors alongside classic Functions triggers and bindings such as HTTP, timer, queue, Service Bus, Event Grid, and Durable Functions.

## Preview availability

| Dimension | Availability |
|---|---|
| **Connector Namespace region** | Any region where [Connector Namespace](https://learn.microsoft.com/en-us/azure/azure-functions/../connector-namespace/connector-namespace-overview) is supported. |
| **Languages** | .NET 10 isolated, Python 3.13+, Node.js 22+ (JS/TS). Java, PowerShell, and Go aren't supported. |
| **Hosting plans** | [Flex Consumption](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) (recommended), [Premium](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>), [Dedicated](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>), and [Container Apps](<../../06_Hosting_Scale_and_Networking/functions_container_apps_hosting/_index.md>). |
| **Pricing** | [Standard Functions pricing](https://azure.microsoft.com/pricing/details/functions/): No extra charge for connector trigger/SDK during preview.<br/>*Connector Namespace has separate billing.* |
