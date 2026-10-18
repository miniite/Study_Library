---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_agent_bindings_agent_framework_dura/02_Add_the_Durable_Functions_and_agen"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework-durable"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a Microsoft Agent Framework agent binding in a Durable orchestration - Add the Durable Functions and agent call

[← Prerequisites](<01_Prerequisites.md>) · [Start the orchestration →](<03_Start_the_orchestration.md>) · section 2/4 of [Use a Microsoft Agent Framework agent binding in a Durable orchestration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Add Microsoft Agent Framework reasoning to a replay-safe Durable Functions orchestration while retaining deterministic workflow logic.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework-durable](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework-durable); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Build `function_app.py` by using the following snippets.

### Create the Foundry chat client

Add the imports and a zero-argument factory that creates a `FoundryChatClient`. Then create `AgentFunctionApp`:

```python
import json
import os

import azure.durable_functions as df
import azure.functions as func
from azurefunctions.agents.extensions.agent_framework import (
    AgentFunctionApp,
    DurableAgentContext,
)

def create_chat_client():
    from agent_framework.foundry import FoundryChatClient
    from azure.identity.aio import DefaultAzureCredential

    return FoundryChatClient(
        project_endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],
        model=os.environ["FOUNDRY_MODEL"],
        credential=DefaultAzureCredential(),
    )
```

The extension calls `create_chat_client()` for each agent activity invocation. The factory uses the project endpoint and model from your local settings and uses `DefaultAzureCredential` for authentication.

### Create the HTTP starter

Add an HTTP-triggered function that starts a new orchestration and returns the standard Durable Functions management payload:

```python
app = AgentFunctionApp(client_factory=create_chat_client)

@app.route(route="orders/orchestrations", methods=["POST"])
@app.durable_client_input(client_name="client")
async def start_order_orchestration(
    req: func.HttpRequest,
    client: df.DurableFunctionsClient,
) -> func.HttpResponse:
    try:
        order = req.get_json()
    except ValueError:
        return func.HttpResponse(
            body=json.dumps({"error": "Order failed validation."}),
            status_code=400,
            mimetype="application/json",
        )

    instance_id = await client.start_new(
        "order_orchestrator",
        client_input=order,
    )
    management = client.create_http_management_payload(req, instance_id)
    return func.HttpResponse(
        body=json.dumps(management),
        status_code=202,
        mimetype="application/json",
        headers={
            "Location": management["statusQueryGetUri"],
            "Retry-After": "10",
        },
    )
```

The starter validates that the request body is JSON, starts `order_orchestrator`, and returns URLs that you use to query and manage the orchestration.

### Prepare the order in an activity

Add a standard activity function that selects the order fields needed by the agent:

```python
@app.activity_trigger(input_name="order")
def prepare_order_activity(order: dict) -> dict:
    return {
        "order_id": order["order_id"],
        "customer_id": order["customer"]["id"],
        "currency": str(order.get("currency", "USD")).upper(),
        "shipping_country_or_region": order["shipping"]["country_or_region"],
        "shipping_method": order["shipping"]["method"],
        "items": order["items"],
    }
```

Activities can perform input validation, calculations, and data minimization without violating orchestration replay constraints.

### Call the agent from the orchestrator

Add a synchronous generator orchestrator that calls the preparation activity and then the agent:

```python
@app.orchestration_trigger(context_name="context")
def order_orchestrator(context: DurableAgentContext):
    prepared_order = yield context.call_activity(
        "prepare_order_activity",
        context.get_input(),
    )

    assessment = yield context.call_agent(
        "order-fulfillment",
        {
            "order": prepared_order,
            "task": "assess fulfillment risk",
        },
    )
    return {
        "order_id": prepared_order["order_id"],
        "risk_assessment": assessment,
    }
```

`context.call_agent()` accepts the logical agent name and a JSON-compatible input. It schedules the extension's hidden agent activity, which resolves `order-fulfillment.agent.md`, creates the Foundry client and agent, performs model and network operations, and closes invocation-owned resources.

The orchestrator doesn't open files, create clients or credentials, or perform network I/O. During replay, it recreates the same activity schedule from recorded inputs and results instead of repeating the agent operation.

## Run locally

1. Start Azurite. With the Azurite CLI installed, run:

    ```console
    azurite --silent --location .azurite
    ```

    You can instead start Azurite from its Visual Studio Code extension.

1. In another terminal, activate the virtual environment from the function app root and start the Functions host:

    ```console
    func start
    ```

You can debug the starter and activity like other Python functions. Because orchestrators replay, avoid relying on breakpoints or side effects inside `order_orchestrator()` to occur only once.
