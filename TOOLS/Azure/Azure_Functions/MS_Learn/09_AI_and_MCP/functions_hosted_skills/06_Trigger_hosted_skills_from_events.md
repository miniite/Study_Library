---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills/06_Trigger_hosted_skills_from_events"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosted skills - Trigger hosted skills from events

[← Create and test with the hosted skills canvas](<05_Create_and_test_with_the_hosted_sk.md>) · [Supported AI tools →](<07_Supported_AI_tools.md>) · section 6/7 of [Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Add AI reasoning to your function apps with Azure Functions hosted skills. Define behavior in Markdown, respond to events, and connect to tools and services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The runtime supports multiple triggers in your app, but only one trigger per `.agent.md` file. A trigger definition has a `type` and an `args` object. The `type` identifies the trigger binding, and `args` contains the trigger-specific settings that configure which event starts the hosted skill.

Common trigger patterns include:

| Pattern | Example |
| --- | --- |
| HTTP | Receive a request, call tools, and return a structured response. |
| Schedule | Run a daily report, digest, cleanup, or reconciliation workflow. |
| Queue or message | Process work items that need model reasoning or tool calls. |
| Storage or database event | React to changed files, records, or events. |
| Connector trigger | React to events from [managed connectors](<../../05_Triggers_and_Bindings/functions_connectors_overview/_index.md>), such as Teams messages, Outlook mail, or calendar events supported by the connector. |

For trigger configuration details, supported types, and `args` reference, see [Azure Functions hosted skills reference](<../functions_hosted_skills_reference/01_Agent_file_reference.md#trigger-configuration>).
