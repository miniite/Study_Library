---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_custom_tool/04_Local_development"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create agent tools using Unity Catalog functions - Local development

[← Step 3: Use the function in your agent](<03_Step_3_Use_the_function_in_your_ag.md>) · [Use the workspace MCP endpoint (legacy) →](<05_Use_the_workspace_MCP_endpoint_leg.md>) · section 4/5 of [Create agent tools using Unity Catalog functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Create and test a Unity Catalog function, then use UCFunctionToolkit to add it to a Python agent as a tool.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For testing trusted Python functions, initialize the client with `execution_mode="local"` and pass it to your framework's toolkit:

```python
client = DatabricksFunctionClient(execution_mode="local")
toolkit = UCFunctionToolkit(function_names=[function_name], client=client)
```

Local mode retrieves the function from Unity Catalog and runs it in a local subprocess. It does not support SQL functions. Use the default serverless mode for production, and run only trusted code. See [Execution modes](https://docs.unitycatalog.io/ai/client/#databricks-function-client-execution-modes).

For timeouts, memory limits, and serverless settings, see the [local execution limits](https://docs.unitycatalog.io/ai/client/#local-mode-1) and [Function Client environment variables](https://docs.unitycatalog.io/ai/client/#environment-variables-for-databricks).
