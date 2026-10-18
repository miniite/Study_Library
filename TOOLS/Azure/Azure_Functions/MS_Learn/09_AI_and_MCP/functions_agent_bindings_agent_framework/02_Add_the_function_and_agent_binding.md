---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_agent_bindings_agent_framework/02_Add_the_function_and_agent_binding"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a Microsoft Agent Framework agent in a Python function - Add the function and agent binding

[← Prerequisites](<01_Prerequisites.md>) · [Run locally →](<03_Run_locally.md>) · section 2/3 of [Use a Microsoft Agent Framework agent in a Python function](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Add Microsoft Agent Framework reasoning to an HTTP-triggered Python function while retaining deterministic application logic.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Build `function_app.py` by using the following snippets.

### Create the Foundry chat client

Add the imports and a zero-argument factory that creates a `FoundryChatClient`:

```python
import json
import os

import azure.functions as func
from agent_framework import Agent
from azurefunctions.agents.extensions.agent_framework import AgentFunctionApp

def create_chat_client():
    from agent_framework.foundry import FoundryChatClient
    from azure.identity.aio import DefaultAzureCredential

    return FoundryChatClient(
        project_endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],
        model=os.environ["FOUNDRY_MODEL"],
        credential=DefaultAzureCredential(),
    )
```

The extension calls `create_chat_client()` for each function invocation. The factory uses the project endpoint and model from your local settings and uses `DefaultAzureCredential` for authentication.

### Prepare the order

Add a small helper that selects only the order fields needed by the agent:

```python
def prepare_order(payload: dict, order_id: str) -> dict:
    return {
        "order_id": order_id,
        "customer_id": payload["customer"]["id"],
        "currency": str(payload.get("currency", "USD")).upper(),
        "shipping_country_or_region": payload["shipping"]["country_or_region"],
        "shipping_method": payload["shipping"]["method"],
        "items": payload["items"],
    }
```

Keeping deterministic input preparation in code lets you control which data reaches the model.

### Create the HTTP function

Create `AgentFunctionApp`, and then add the HTTP trigger and agent binding:

```python
app = AgentFunctionApp(client_factory=create_chat_client)

@app.route(route="orders/{orderId}", methods=["POST"])
@app.markdown_agent(
    arg_name="order_agent",
    agent_name="order-fulfillment",
)
async def process_order(
    req: func.HttpRequest,
    order_agent: Agent,
) -> func.HttpResponse:
    try:
        prepared_order = prepare_order(
            req.get_json(),
            req.route_params["orderId"],
        )
    except (KeyError, TypeError, ValueError):
        return func.HttpResponse(
            body=json.dumps({"error": "Order failed validation."}),
            status_code=400,
            mimetype="application/json",
        )

    response = await order_agent.run(
        json.dumps(
            {
                "order": prepared_order,
                "task": "assess fulfillment readiness",
            }
        )
    )
    return func.HttpResponse(
        body=json.dumps(
            {
                "order_id": prepared_order["order_id"],
                "assessment": response.text,
            }
        ),
        mimetype="application/json",
    )
```

`AgentFunctionApp` retains the capabilities of `FunctionApp`. The standard `route` decorator defines the HTTP trigger. The `markdown_agent` decorator resolves `order-fulfillment.agent.md` and injects a Microsoft Agent Framework `Agent` into the `order_agent` parameter.

The handler prepares the input before it explicitly calls `order_agent.run()`. The extension creates a fresh client, `Agent`, and credential for each invocation and closes these resources when the invocation ends.
