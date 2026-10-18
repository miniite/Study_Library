---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_connectors_overview"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-connectors-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use managed connectors in Azure Functions

**Learn page, split into 8 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-connectors-overview)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Azure Functions integrates with Azure Connector Namespace so that you can create managed connectors to interact with services like Office 365, Teams, and SharePoint and respond to events in these services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-connectors-overview](https://learn.microsoft.com/en-us/azure/azure-functions/functions-connectors-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By using managed connectors, your functions can react to events and call operations in services like Microsoft 365, Microsoft Teams, SharePoint, and many third-party systems without writing webhook setup code or managing OAuth tokens. Azure Functions integrates with Azure Connector Namespace to provide a trigger and an SDK that lets you focus on business logic while the connector namespace handles webhooks, authentication, and retries.

> **Note**
> Azure Connector Namespace integration for Azure Functions is currently in public preview. Features, configuration names, and support for specific managed connectors can change before general availability (GA). Use of this feature is subject to the [supplemental terms of use for Microsoft Azure previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).
>
> Only C#, Node.js, and Python language stacks are currently supported.

## Sections (read in order)

1. [How connectors enhance Functions](<01_How_connectors_enhance_Functions.md>)
2. [When to use connectors](<02_When_to_use_connectors.md>)
3. [Relationship to other Azure integration options](<03_Relationship_to_other_Azure_integr.md>)
4. [Packages and prerequisites](<04_Packages_and_prerequisites.md>)
5. [Connector-based triggers](<05_Connector_based_triggers.md>)
6. [Authenticate your functions to a connector namespace](<06_Authenticate_your_functions_to_a_c.md>)
7. [Using connectors in your code](<07_Using_connectors_in_your_code.md>)
8. [Related articles](<08_Related_articles.md>)
