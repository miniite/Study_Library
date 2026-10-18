---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/structured_retrieval_tools/02_Query_a_specific_Genie_Agent_from"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect agents to structured data - Query a specific Genie Agent from Python

[← Query data with Genie One](<01_Query_data_with_Genie_One.md>) · [Run SQL with the Databricks SQL MCP →](<03_Run_SQL_with_the_Databricks_SQL_MC.md>) · section 2/4 of [Connect agents to structured data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Connect Python agents to structured data with Genie One, a specific Genie Agent, Databricks SQL, or Unity Catalog functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use [AI Bridge](https://api-docs.databricks.com/python/databricks-ai-bridge/index.html) to expose a specific Genie Agent as a tool in your Python agent. AI Bridge handles requests, polling, and query results through the [Genie API](<../../11_Genie/conversation_api/_index.md>).

For Claude Code or Codex, install [Databricks AI Tools](https://learn.microsoft.com/en-us/azure/databricks/agent-skills/) to use the [Genie Agents skill](https://github.com/databricks/databricks-agent-skills/tree/main/skills/databricks-genie-agents) through the Databricks CLI.

### Before you start

1. Use Python 3.12. For local development, [sign in with the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication#u2m-auth), using the `DEFAULT` profile so the Python clients can find your credentials.
2. Choose a [Genie Agent](<../../11_Genie/set_up/_index.md>) that your identity can access, with the required warehouse and data permissions. Copy its space ID from **Settings** and replace `<genie-agent-id>` with that ID.
3. Replace `<model-endpoint>` with a [Azure Databricks model endpoint that supports tool calling](<../../12_Unity_Gateway/function_calling/_index.md>) and that you have permission to query.
4. Run the installation command for your framework in a terminal. In a notebook, use `%pip` and restart Python after installation. Run examples with `await` in a notebook that supports top-level `await`.

### Run your agent

Both examples let the model call `ask_genie` and use the result in its answer. The `Genie` client from `databricks-ai-bridge` can also be wrapped as a Python function tool in other frameworks. The OpenAI Agents SDK tab shows this client without a LangChain dependency.

#### LangGraph

This example wraps AI Bridge's [`GenieAgent` helper](https://api-docs.databricks.com/python/databricks-ai-bridge/latest/databricks_langchain.html#databricks_langchain.GenieAgent) as a LangChain tool.

```bash
pip install --upgrade databricks-langchain langgraph
```

```python
from databricks_langchain import ChatDatabricks
from databricks_langchain.genie import GenieAgent
from langchain_core.tools import tool
from langgraph.prebuilt import create_react_agent

genie = GenieAgent(genie_space_id="<genie-agent-id>")

@tool
def ask_genie(question: str) -> str:
    """Ask the configured Genie Agent a question about its business data."""
    response = genie.invoke({
        "messages": [{"role": "user", "content": question}]
    })
    return response["messages"][-1].content

agent = create_react_agent(
    ChatDatabricks(endpoint="<model-endpoint>"),
    tools=[ask_genie],
)
result = agent.invoke({
    "messages": [{
        "role": "user",
        "content": "Use Genie to find total sales last month.",
    }]
})
print(result["messages"][-1].content)
```

#### OpenAI Agents SDK

This example uses the [AI Bridge `Genie` client](https://github.com/databricks/databricks-ai-bridge/blob/main/src/databricks_ai_bridge/genie.py) and the OpenAI Agents SDK's `function_tool` decorator. The model runs on Azure Databricks.

```bash
pip install --upgrade databricks-ai-bridge databricks-openai openai-agents
```

```python
from agents import Agent, Runner, function_tool
from agents import set_default_openai_api, set_default_openai_client
from agents.tracing import set_trace_processors
from databricks_ai_bridge.genie import Genie
from databricks_openai import AsyncDatabricksOpenAI

set_default_openai_client(AsyncDatabricksOpenAI())
set_default_openai_api("chat_completions")
set_trace_processors([])
genie = Genie(space_id="<genie-agent-id>", return_pandas=False)

@function_tool
def ask_genie(question: str) -> str:
    """Ask the configured Genie Agent a question about its business data."""
    return genie.ask_question(question).result

agent = Agent(
    name="Data analyst",
    instructions="Use ask_genie to answer questions about business data.",
    model="<model-endpoint>",
    tools=[ask_genie],
)
result = await Runner.run(agent, "What were total sales last month?")
print(result.final_output)
```

Check the agent's output or traces to confirm it calls `ask_genie` and uses the result. These examples start a new Genie conversation for each tool call. To retain context, save the returned conversation ID for each user's conversation and pass it on the next call:

- `GenieAgent`: read `response["conversation_id"]` and include `"conversation_id"` alongside `"messages"` in the next input dictionary.
- `Genie`: read `response.conversation_id` and pass it as `conversation_id` to `ask_question()`.

For client options and implementation details, see the [AI Bridge repository](https://github.com/databricks/databricks-ai-bridge), including the [`GenieAgent` helper](https://github.com/databricks/databricks-ai-bridge/blob/main/integrations/langchain/src/databricks_langchain/genie.py) and the [`Genie` client](https://github.com/databricks/databricks-ai-bridge/blob/main/src/databricks_ai_bridge/genie.py).

When hosting your agent on Databricks Apps, [add the Genie Agent as an app resource](<../../19_Apps/genie.md#genie-space-add>) with **Can run** permission. The app's service principal also needs access to the model endpoint and the underlying warehouse and data.
