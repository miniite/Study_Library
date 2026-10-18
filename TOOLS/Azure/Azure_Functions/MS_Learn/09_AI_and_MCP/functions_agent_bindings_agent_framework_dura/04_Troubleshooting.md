---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_agent_bindings_agent_framework_dura/04_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework-durable"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a Microsoft Agent Framework agent binding in a Durable orchestration - Troubleshooting

[← Start the orchestration](<03_Start_the_orchestration.md>) · [overview ↑](<_index.md>) · section 4/4 of [Use a Microsoft Agent Framework agent binding in a Durable orchestration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Add Microsoft Agent Framework reasoning to a replay-safe Durable Functions orchestration while retaining deterministic workflow logic.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework-durable](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework-durable); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

+Use the following guidance to resolve common issues when you run the function app locally:
+
+ **The agent definition can't be found:** Run `func start` from the function app root and confirm that `order-fulfillment.agent.md` is in that directory.
+ **Foundry authentication fails:** Run `az login`, verify the active tenant and subscription, and confirm that your identity can access the Foundry project.
+ **The Durable extension fails to load:** Confirm that the `durable` extra is specified in `requirements.txt` and that the extension bundle can be downloaded.
+ **The orchestration remains Pending:** Confirm that Azurite is running and `AzureWebJobsStorage` points to the storage service used by the Functions host.
+ **The orchestration fails in `prepare_order_activity`:** Confirm that the request includes `order_id`, a customer ID, shipping information, and at least one item.
+ **The agent activity fails:** Inspect the Functions host logs and instance status for Foundry authentication, model, or quota errors.

## Related content

+ [Agent bindings for Python function apps](<../functions_agent_bindings/_index.md>)
+ [Invoke an agent directly from a Python function](<../functions_agent_bindings_agent_framework/_index.md>)
+ [Complete Durable Microsoft Agent Framework sample](https://github.com/Azure/azure-functions-python-extensions/tree/dev/azurefunctions-agents-extensions-agent-framework/samples/agent_samples_agent-framework_durable)
+ [Durable Functions overview](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview)
+ [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/agent-framework-overview)
