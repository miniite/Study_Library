---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_agent_bindings_agent_framework/03_Run_locally"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a Microsoft Agent Framework agent in a Python function - Run locally

[← Add the function and agent binding](<02_Add_the_function_and_agent_binding.md>) · [overview ↑](<_index.md>) · section 3/3 of [Use a Microsoft Agent Framework agent in a Python function](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Add Microsoft Agent Framework reasoning to an HTTP-triggered Python function while retaining deterministic application logic.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Start Azurite. With the Azurite CLI installed, run:

    ```console
    azurite --silent --location .azurite
    ```

    You can instead start Azurite from its Visual Studio Code extension.

1. In another terminal, activate the virtual environment from the function app root and start the Functions host:

    ```console
    func start
    ```

You can debug the app like any other Python function app. Set breakpoints in `prepare_order()` and `process_order()` to step through deterministic input processing and agent invocation.

### Invoke the HTTP function

Send a valid order. The route supplies the order ID:

```bash
curl -X POST http://localhost:7071/orders/42 \
  -H "Content-Type: application/json" \
    -d '{"customer":{"id":"C-1007","loyalty_tier":"gold"},"currency":"usd","shipping":{"country_or_region":"ca","method":"overnight"},"items":[{"sku":"A-100","quantity":2,"unit_price":"24.95"}]}'
```

The response contains the route order ID and the agent's assessment:

```json
{
  "order_id": "42",
  "assessment": "<model-generated fulfillment assessment>"
}
```

Malformed JSON or an order that doesn't contain the required fields returns HTTP `400`:

```json
{
  "error": "Order failed validation."
}
```

## Troubleshooting

+ **Agent definition isn't found:** Run `func start` from the function app root and confirm that `order-fulfillment.agent.md` is in that directory.
+ **Foundry authentication fails:** Run `az login`, verify the active tenant and subscription, and confirm that your identity can access the Foundry project.
+ **The HTTP function returns 400:** Confirm that the request contains an order ID in the route, a customer, shipping information, and at least one item.

## Related content

+ [Agent bindings for Python function apps](<../functions_agent_bindings/_index.md>)
+ [Use an agent binding in a Durable orchestration](<../functions_agent_bindings_agent_framework_dura/_index.md>)
+ [Complete Microsoft Agent Framework agent binding sample](https://github.com/Azure/azure-functions-python-extensions/tree/dev/azurefunctions-agents-extensions-agent-framework/samples/agent_samples_agent-framework)
+ [Azure Functions Python developer guide](<../../04_Languages_and_Development/functions_reference_python/_index.md>)
+ [Azure Functions triggers and bindings concepts](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>)
+ [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/agent-framework-overview)
