---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_agent_bindings/05_Configure_the_agent_client_and_too"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent bindings for Python in Azure Functions - Configure the agent client and tools

[← Define an agent binding](<04_Define_an_agent_binding.md>) · [Shared agent skills and MCP servers →](<06_Shared_agent_skills_and_MCP_server.md>) · section 5/8 of [Agent bindings for Python in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Add agentic behaviors to existing Python functions while keeping deterministic application logic in code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configure a zero-argument `client_factory` when you construct `AgentFunctionApp`. The factory returns a fresh client supported by the provider package. You can also pass Microsoft Agent Framework tool objects or Python callables through the `tools` parameter at the app level. A binding can override the app-level client factory and tools when it requires different behavior.

For example, the following HTTP-triggered function uses an agent binding that makes `lookup_inventory` available as a tool only to `order_agent`:

```python
def lookup_inventory(product_id: str) -> str:
    """Return the available inventory for a product."""
    return f"Inventory is available for {product_id}."

@app.markdown_agent(
    arg_name="order_agent",
    agent_name="order-fulfillment",
    tools=[lookup_inventory],
)
async def process_order(
    req: func.HttpRequest,
    order_agent: Agent,
) -> func.HttpResponse:
    response = await order_agent.run(req.get_body().decode())
    return func.HttpResponse(response.text)
```

Keep these considerations in mind when you configure the agent client and tools:

+ The base agent extension is provider-neutral. A provider package integrates a specific agent SDK and defines the supported client and agent types.
+ The currently supported Microsoft Agent Framework provider package doesn't select or configure a model provider for your application. Your client factory determines which supported Microsoft Agent Framework chat client and model the agent uses.
+ The extension passes the entire `.agent.md` file to the configured provider as agent instructions. It doesn't parse model settings, tools, YAML front matter, or other runtime configuration from the file.
