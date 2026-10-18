---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills/01_When_to_use_hosted_skills"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosted skills - When to use hosted skills

[← overview](<_index.md>) · [Why use Functions for your AI apps? →](<02_Why_use_Functions_for_your_AI_apps.md>) · section 1/7 of [Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Add AI reasoning to your function apps with Azure Functions hosted skills. Define behavior in Markdown, respond to events, and connect to tools and services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Azure Functions hosted skills when a business event needs AI reasoning before taking an action. For example:

+ **Triage incoming email.** A connector trigger fires when a complaint arrives in a shared mailbox. The hosted skill reads the message, classifies severity, and routes it to the right support queue.
+ **Enrich new CRM leads.** A connector trigger fires when a lead is added to Salesforce or Dynamics 365. The hosted skill searches the web for context about the lead and sends a summary to the assigned salesperson.
+ **Validate data changes.** A blob or database trigger fires when a revenue record is updated. The hosted skill checks whether revenue dropped below a threshold, generates an explanation, and starts a review workflow.
+ **Serve a domain-specific MCP tool.** An external agent or agent harness calls a hosted skill through HTTP or MCP. The hosted skill applies AI logic to data in storage or a database and returns a structured response, acting as a smart, domain-specific tool that other AI clients can consume.

Hosted skills are a good fit when you need event-driven triggers, AI reasoning with tools, and the operational features of Azure Functions (managed identity, monitoring, scale-to-zero, and virtual network integration).
