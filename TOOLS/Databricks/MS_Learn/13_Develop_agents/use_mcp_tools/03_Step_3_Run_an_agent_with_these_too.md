---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/use_mcp_tools/03_Step_3_Run_an_agent_with_these_too"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use MCP tools in a Python agent - Step 3: Run an agent with these tools

[← Step 2: Connect to your server](<02_Step_2_Connect_to_your_server.md>) · [Deploy and share when you're ready →](<04_Deploy_and_share_when_you_re_ready.md>) · section 3/4 of [Use MCP tools in a Python agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use MCP tools from a Python agent with LangGraph, the OpenAI Agents SDK, or the OpenAI client. Sign in, discover tools, and make a first call.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Choose your framework, install its package, and append its Python example to `mcp_agent.py`. Each example uses the same `server_url` and workspace sign-in from step 2.

### LangGraph

The example converts MCP content blocks to the model's chat message format with `convert_to_openai_messages`.

```bash
pip install --upgrade databricks-langchain langgraph
```

```python
import asyncio
from databricks_langchain import (
    ChatDatabricks,
    DatabricksMCPServer,
    DatabricksMultiServerMCPClient,
)
from langchain_core.messages import convert_to_openai_messages
from langgraph.prebuilt import create_react_agent

async def main():
    client = DatabricksMultiServerMCPClient([
        DatabricksMCPServer(
            name="my-mcp-server",
            url=server_url,
            workspace_client=workspace_client,
        ),
    ])
    agent = create_react_agent(
        ChatDatabricks(endpoint="databricks-claude-sonnet-4-5"),
        tools=await client.get_tools(),
        prompt=lambda state: convert_to_openai_messages(state["messages"]),
    )
    task = input("Ask the agent to use a tool: ")
    result = await agent.ainvoke({
        "messages": [{"role": "user", "content": task}],
    })
    for message in result["messages"]:
        print(message)

asyncio.run(main())
```

Deployment notebook (optional)

For Model Serving deployment, adapt this notebook to use your server URL:

#### LangGraph MCP tool-calling agent

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/langgraph-mcp-tool-calling-agent.html)

### OpenAI Agents SDK

```bash
pip install --upgrade databricks-openai openai-agents
```

```python
import asyncio
from agents import Agent, Runner, set_default_openai_api, set_default_openai_client
from agents.mcp import MCPServerStreamableHttpParams
from agents.tracing import set_trace_processors
from databricks_openai import AsyncDatabricksOpenAI
from databricks_openai.agents.mcp_server import McpServer

set_default_openai_client(AsyncDatabricksOpenAI())
set_default_openai_api("chat_completions")
set_trace_processors([])

async def main():
    async with McpServer(
        name="my-mcp-server",
        params=MCPServerStreamableHttpParams(url=server_url),
        workspace_client=workspace_client,
    ) as server:
        agent = Agent(
            name="Tool-using agent",
            instructions="Use the available tools to answer the user's question.",
            model="databricks-claude-sonnet-4-5",
            mcp_servers=[server],
        )
        task = input("Ask the agent to use a tool: ")
        result = await Runner.run(agent, task)
        for item in result.new_items:
            print(item.to_input_item())

asyncio.run(main())
```

Deployment notebook (optional)

For Model Serving deployment, adapt this notebook to use your server URL:

#### Agents SDK MCP tool-calling agent

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/agents-sdk-mcp-tool-calling-agent.html)

### OpenAI client

```bash
pip install --upgrade databricks-openai
```

This example runs the tool-calling loop explicitly using the OpenAI-compatible client.

```python
import json
from databricks_openai import DatabricksOpenAI, McpServerToolkit

toolkit = McpServerToolkit(url=server_url, workspace_client=workspace_client)
tools_by_name = {tool.name: tool for tool in toolkit.get_tools()}
model_client = DatabricksOpenAI()
messages = [{"role": "user", "content": input("Ask the agent to use a tool: ")}]

for _ in range(10):
    response = model_client.chat.completions.create(
        model="databricks-claude-sonnet-4-5",
        messages=messages,
        tools=[tool.spec for tool in tools_by_name.values()],
    )
    message = response.choices[0].message
    messages.append(message.model_dump(exclude_none=True))
    if not message.tool_calls:
        print(message.content)
        break
    for call in message.tool_calls:
        try:
            tool = tools_by_name.get(call.function.name)
            if tool is None:
                raise ValueError(f"Unknown tool: {call.function.name}")
            arguments = json.loads(call.function.arguments or "{}")
            if not isinstance(arguments, dict):
                raise ValueError("Tool arguments must be a JSON object.")
            output = tool.execute(**arguments)
        except Exception as error:
            output = json.dumps({"error": str(error)})
        print(call.function.name, output)
        messages.append({
            "role": "tool",
            "tool_call_id": call.id,
            "content": str(output),
        })
else:
    raise RuntimeError("The agent reached the tool-calling limit.")
```

Deployment notebook (optional)

For Model Serving deployment, adapt this notebook to use your server URL:

#### OpenAI MCP tool-calling agent

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/openai-mcp-tool-calling-agent.html)

Run `python mcp_agent.py` again. When prompted, ask for the read-only task you chose, including any required inputs. For example, if your server has a ticket search tool, ask it to find open tickets in a specific project.

Check the printed conversation for a tool call, its result, and the agent's answer. An answer without a tool call doesn't confirm that the MCP server was used.

### Call a tool directly to troubleshoot

Use the tool name and input schema printed in step 2. This example prompts for the name and arguments so it works with your server's tools. Run it after the connection code in step 2:

```python
import json

tool_name = input("Read-only tool name: ")
arguments = json.loads(input("Tool arguments as a JSON object: "))
result = mcp_client.call_tool(tool_name, arguments)
print(result)
```

Check that the result has no tool error and contains the data you expected.

Discover tool names and input schemas with `list_tools()` before calling a tool. Result formats vary by tool:

- If `structuredContent` is present, use that structured result directly. A tool can describe its shape with `outputSchema`.
- Otherwise, inspect the `content` blocks. Parse a text block as JSON only if the tool returns JSON. MCP also supports plain text and other content types.
- Check `isError` and inspect a sample response before relying on particular output fields.
