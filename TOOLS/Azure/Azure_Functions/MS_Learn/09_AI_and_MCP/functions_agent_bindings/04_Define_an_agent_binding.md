---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_agent_bindings/04_Define_an_agent_binding"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent bindings for Python in Azure Functions - Define an agent binding

[← How an agent binding works](<03_How_an_agent_binding_works.md>) · [Configure the agent client and tools →](<05_Configure_the_agent_client_and_too.md>) · section 4/8 of [Agent bindings for Python in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Add agentic behaviors to existing Python functions while keeping deterministic application logic in code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example uses the currently supported Microsoft Agent Framework provider to add an `Agent` to an HTTP-triggered function. The function constructs the task in code, invokes the agent, and returns the agent response:

```python
import azure.functions as func
from agent_framework import Agent
from azurefunctions.agents.extensions.agent_framework import AgentFunctionApp

app = AgentFunctionApp(client_factory=create_chat_client)

@app.function_name(name="ProcessOrder")
@app.route(route="orders/{orderId}", methods=["POST"])
@app.markdown_agent(
    arg_name="order_agent",
    agent_name="order-fulfillment",
)
async def process_order(
    req: func.HttpRequest,
    order_agent: Agent,
) -> func.HttpResponse:
    task = (
        "Validate the order and return fulfillment guidance for "
        f"{req.route_params['orderId']}."
    )
    response = await order_agent.run(task)
    return func.HttpResponse(response.text)
```

The `arg_name` value must match the injected handler parameter. To inject multiple agents into the same function, stack `markdown_agent` decorators and use a unique `arg_name` and handler parameter for each agent binding. The `agent_name` value identifies the instructions file. In this example, `order-fulfillment` must resolve to exactly one of these locations:

```text
<app_root>/order-fulfillment.agent.md
<app_root>/agents/order-fulfillment.agent.md
```

If both files exist, the definition is ambiguous and app startup fails. Agent names can't contain absolute paths, path separators, or traversal components. Files that resolve outside the application root aren't allowed.
