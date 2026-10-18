---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_custom_tool"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create agent tools using Unity Catalog functions

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool)

<!-- explainer:start -->
> **From Microsoft Learn** - Create and test a Unity Catalog function, then use UCFunctionToolkit to add it to a Python agent as a tool.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Unity Catalog functions when your agent needs to run predefined logic, such as a [SQL query whose parameters the agent supplies](<../structured_retrieval_tools/_index.md>). For other tools, start with [MCPs](<../../12_Unity_Gateway/mcp_tools.md>).

This guide uses [Unity Catalog AI](https://docs.unitycatalog.io/ai/quickstart/) to create a small Python function, test it, and add it to an agent using your choice of framework. If you already have a function, install the libraries in step 1 and go to [step 3](#using-ucfunctiontoolkit).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 2: Create and test a function](<02_Step_2_Create_and_test_a_function.md>)
3. [Step 3: Use the function in your agent](<03_Step_3_Use_the_function_in_your_ag.md>)
4. [Local development](<04_Local_development.md>)
5. [Use the workspace MCP endpoint (legacy)](<05_Use_the_workspace_MCP_endpoint_leg.md>)
