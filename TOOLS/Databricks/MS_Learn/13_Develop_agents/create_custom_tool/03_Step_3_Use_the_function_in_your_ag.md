---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_custom_tool/03_Step_3_Use_the_function_in_your_ag"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create agent tools using Unity Catalog functions - Step 3: Use the function in your agent

[← Step 2: Create and test a function](<02_Step_2_Create_and_test_a_function.md>) · [Local development →](<04_Local_development.md>) · section 3/5 of [Create agent tools using Unity Catalog functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Create and test a Unity Catalog function, then use UCFunctionToolkit to add it to a Python agent as a tool.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Set `function_name` to your function's full name, then run the example for your framework. Each uses `UCFunctionToolkit` to call the function directly.

```python
from unitycatalog.ai.core.databricks import DatabricksFunctionClient

function_name = "my_catalog.my_schema.add_numbers"
client = DatabricksFunctionClient()
question = "Use the tool to add 2.0 and 3.0."
```

### LangGraph

This example uses the `databricks-claude-sonnet-4-5` endpoint. Replace it with a tool-calling model available in your workspace.

```python
from databricks_langchain import ChatDatabricks, UCFunctionToolkit
from langgraph.prebuilt import create_react_agent

toolkit = UCFunctionToolkit(function_names=[function_name], client=client)
agent = create_react_agent(
    ChatDatabricks(endpoint="databricks-claude-sonnet-4-5"),
    tools=toolkit.tools,
)
result = agent.invoke({"messages": [{"role": "user", "content": question}]})
print(result["messages"][-1].content)
```

See the [LangChain integration reference](https://docs.unitycatalog.io/ai/integrations/langchain/).

### OpenAI

Set the `OPENAI_API_KEY` and `OPENAI_MODEL` environment variables for your notebook process. Use a model that supports tool calling, and store the API key in a [Azure Databricks secret](<../../26_Security_compliance/secrets/_index.md>).

```python
import os
from openai import OpenAI
from unitycatalog.ai.openai.toolkit import UCFunctionToolkit
from unitycatalog.ai.openai.utils import generate_tool_call_messages

toolkit = UCFunctionToolkit(function_names=[function_name], client=client)
model_client = OpenAI()
messages = [{"role": "user", "content": question}]

for _ in range(10):
    response = model_client.chat.completions.create(
        model=os.environ["OPENAI_MODEL"],
        messages=messages,
        tools=toolkit.tools,
    )
    if not response.choices[0].message.tool_calls:
        print(response.choices[0].message.content)
        break
    messages.extend(generate_tool_call_messages(response=response, client=client))
else:
    raise RuntimeError("The agent reached the tool-calling limit.")
```

The helper runs the requested functions and formats their results for the next model call. See the [OpenAI integration reference](https://docs.unitycatalog.io/ai/integrations/openai/).

### Anthropic

Set the `ANTHROPIC_API_KEY` and `ANTHROPIC_MODEL` environment variables for your notebook process. Use a model that supports tool calling, and store the API key in a [Azure Databricks secret](<../../26_Security_compliance/secrets/_index.md>).

```python
import os
from anthropic import Anthropic
from unitycatalog.ai.anthropic.toolkit import UCFunctionToolkit
from unitycatalog.ai.anthropic.utils import generate_tool_call_messages

toolkit = UCFunctionToolkit(function_names=[function_name], client=client)
model_client = Anthropic()
messages = [{"role": "user", "content": question}]

for _ in range(10):
    response = model_client.messages.create(
        model=os.environ["ANTHROPIC_MODEL"],
        max_tokens=1024,
        tools=toolkit.tools,
        messages=messages,
    )
    if response.stop_reason != "tool_use":
        print("\n".join(block.text for block in response.content if block.type == "text"))
        break
    messages.extend(
        generate_tool_call_messages(
            response=response, client=client, conversation_history=[],
        )
    )
else:
    raise RuntimeError("The agent reached the tool-calling limit.")
```

The helper runs the requested functions. Append its messages to the conversation before the next model call. See the [Anthropic integration reference](https://docs.unitycatalog.io/ai/integrations/anthropic/).

### LlamaIndex

This example uses an OpenAI model. Set the `OPENAI_API_KEY` and `OPENAI_MODEL` environment variables for your notebook process. Use a model that supports tool calling, and store the API key in a [Azure Databricks secret](<../../26_Security_compliance/secrets/_index.md>).

```python
import os
from llama_index.core.agent.workflow import FunctionAgent
from llama_index.llms.openai import OpenAI
from unitycatalog.ai.llama_index.toolkit import UCFunctionToolkit

toolkit = UCFunctionToolkit(function_names=[function_name], client=client)
agent = FunctionAgent(
    tools=toolkit.tools,
    llm=OpenAI(model=os.environ["OPENAI_MODEL"]),
)
result = await agent.run(user_msg=question)
print(result)
```

Run the last two lines in a notebook cell that supports `await`. See the [LlamaIndex integration reference](https://docs.unitycatalog.io/ai/integrations/llamaindex/).

The agent calls `add_numbers` and returns an answer containing `5`. If you use an existing function, change `question` to a task that function supports.

For deployment and authentication, see [Build a custom agent](<../author_agent/_index.md>) and [Agent authentication](<../agent_authentication/_index.md>).
