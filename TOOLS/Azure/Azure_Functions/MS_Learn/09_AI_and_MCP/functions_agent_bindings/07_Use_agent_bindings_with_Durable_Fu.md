---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_agent_bindings/07_Use_agent_bindings_with_Durable_Fu"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent bindings for Python in Azure Functions - Use agent bindings with Durable Functions

[← Shared agent skills and MCP servers](<06_Shared_agent_skills_and_MCP_server.md>) · [Project files →](<08_Project_files.md>) · section 7/8 of [Agent bindings for Python in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Add agentic behaviors to existing Python functions while keeping deterministic application logic in code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Agent bindings support hybrid, long-running workflows through an optional Durable Functions integration. A synchronous generator orchestrator calls `context.call_agent()` and yields the resulting task:

```python
from typing import Any

from azurefunctions.agents.extensions.agent_framework import AgentFunctionApp

app = AgentFunctionApp(client_factory=create_chat_client)

@app.orchestration_trigger(context_name="context")
def order_orchestrator(context: Any):
    assessment = yield context.call_agent(
        "order-fulfillment",
        {"order": context.get_input()},
    )
    return assessment
```

`call_agent()` schedules a hidden activity that resolves the agent definition and performs all model, file system, credential, tool, and network operations. The orchestrator only creates a deterministic, JSON-serializable schema-v1 request. As a result, orchestration replay doesn't repeat nondeterministic agent operations.

Durable agent calls use the provider and shared capabilities configured by `AgentFunctionApp`. Inputs and outputs must be JSON serializable.

Durable Functions support is optional. Applications that don't use it don't need to install or import Durable Functions. To use `orchestration_trigger` and `context.call_agent()`, install the supported provider package with its Durable dependency extra.
