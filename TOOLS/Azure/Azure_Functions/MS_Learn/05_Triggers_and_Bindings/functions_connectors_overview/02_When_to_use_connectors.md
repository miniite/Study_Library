---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_connectors_overview/02_When_to_use_connectors"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-connectors-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use managed connectors in Azure Functions - When to use connectors

[← How connectors enhance Functions](<01_How_connectors_enhance_Functions.md>) · [Relationship to other Azure integration options →](<03_Relationship_to_other_Azure_integr.md>) · section 2/8 of [Use managed connectors in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how Azure Functions integrates with Azure Connector Namespace so that you can create managed connectors to interact with services like Office 365, Teams, and SharePoint and respond to events in these services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-connectors-overview](https://learn.microsoft.com/en-us/azure/azure-functions/functions-connectors-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use connectors when your functions mainly need to interact with external services rather than run complex custom logic. Consider these ways to use managed connectors in your function apps:

- **React to external events**  
  Your app must handle events raised by externally connected services (new emails, calendar invites, files, list items, Teams activity), but you don't want to spend the effort coding  webhook registrations, handshake validation, and OAuth refreshes. Consider a case where your function runs to process new emails delivered in a monitored Office 365 Outlook folder, classifies the message, calls the Office 365 connector for enrichment, and flags or moves the email. All of this distributed work is done by your app without ever having to worry about refresh tokens, which is handled by your connector namespace.

- **Replace custom service clients**   
  Your function code already calls Microsoft 365 or third-party APIs by using custom HTTP clients, which requires you to manage secrets, scopes, and retry policies across many connections, which can quickly become a maintenance burden. You can instead use the typed clients in connector SDKs directly in your function code and let managed connectors handle the connections themselves.

- **Leverage an existing app deployment**  
  You already built an event-driven function app project with a deployment pipeline and monitoring tools. You can use managed connectors to add a new external service trigger-based function in the same project and take advantage of the existing infrastructure. For example, a function app that used to rely on message queues or Logic Apps can now react directly to Teams activity and connect to Office 365 for in-organization checks and manager lookups.

- **Agentic workflows**  
  You're building workflows where a function receives an event, reasons with an AI model, and then acts back into an external service through a connector operation. You can leverage the [Azure Functions hosted skills](<../../09_AI_and_MCP/functions_hosted_skills/_index.md>) to program your agentic workflow while still taking advantage of managed connector-based triggers and managed connector SDKs.

- **Code-first control with managed integration**  
  You want managed connectors to simplify inbound and outbound communication with external service, but you prefer a code-first programming model and full control over the orchestration, including branching, managing authentication between steps, and reusing your existing libraries.

    > **Tip**
    > When the workload is pure orchestration across connectors with no custom code, Logic Apps Standard remains the simplest choice. For more information, see [Relationship to other Azure integration options](#relationship-to-other-azure-integration-options).
