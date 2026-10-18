---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_hosted_skills/04_Authorize_the_connection"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build an event-driven AI app with Azure Functions hosted skills - Authorize the connection

[← Review the project](<03_Review_the_project.md>) · [Use the debug chat UI →](<05_Use_the_debug_chat_UI.md>) · section 4/6 of [Quickstart: Build an event-driven AI app with Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to create and deploy an event-driven AI app that uses a model deployment, sandboxed execution, and optional MCP tools from a Microsoft 365 Outlook connector with Azure Functions hosted skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The deployment creates a Connector Namespace with a Microsoft 365 Outlook connection and a managed MCP server. This setup lets the timer-hosted skill send email through connector tools without custom Outlook API code. Before the hosted skill can send email, authorize the connection by signing in to a Microsoft 365 account that can send email.

1. In the [Azure portal](https://portal.azure.com), search for `Connector Namespace`.

1. Open the Connector Namespace resource created by `azd`. The resource is in the resource group created by `azd`, whose name starts with `rg-` and includes the environment name you chose during `azd init` (`serverless-agents` if you used the example command).

    Selecting the resource opens the Connector Namespaces portal, a separate experience for browsing and managing the connections, triggers, and MCP servers in the namespace.

1. In the Connector Namespaces portal, find the Microsoft 365 Outlook connector, and then open the connection created by the deployment.

1. Select **Authenticate**, and then sign in with the Microsoft 365 account that can send email.

After authentication succeeds, the function app's managed identity can call the managed MCP server, which uses the authorized connection to send email.
