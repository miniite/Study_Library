---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_legacy_schema/01_Author_a_legacy_ChatAgent_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-legacy-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Legacy input and output agent schema (Model Serving) - Author a legacy ChatAgent agent

[← overview](<_index.md>) · [Author a legacy ChatModel agent →](<02_Author_a_legacy_ChatModel_agent.md>) · section 1/2 of [Legacy input and output agent schema (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - The agent schemas ChatAgent, ChatModel, SplitChatMessageRequest, and StringResponse have been deprecated. If you use any of these legacy schemas, Databricks recommends migrating to the ResponsesAgent schema.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-legacy-schema](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-legacy-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The MLflow [`ChatAgent`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ChatAgent) interface is similar to, but not strictly compatible with, the OpenAI `ChatCompletion` schema.

![ChatAgent easily wraps existing agents for Databricks compatibility.](<../../_media/chat_agent_overview_ec62b3_42cd97.svg>)

To learn how to create a `ChatAgent`, see the examples in the following section and [MLflow documentation - What is the ChatAgent interface](https://mlflow.org/docs/latest/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ChatAgent).

To author and deploy agents using `ChatAgent`, install the following`:

- `databricks-agents` 0.16.0 or above
- `mlflow` 2.20.2 or above
- Python 3.10 or above.
  - To meet this requirement, you can use serverless compute or Databricks Runtime 13.3 LTS or above.

```python
%pip install -U -qqqq databricks-agents==0.16.0 mlflow==2.20.2
```

### What if I already have an agent?

If you already have an agent built with LangChain, LangGraph, or a similar framework, you don't need to rewrite your agent to use it on Databricks. Instead, just wrap your existing agent with the MLflow `ChatAgent` interface:

1. Write a Python wrapper class that inherits from [`mlflow.pyfunc.ChatAgent`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ChatAgent).

   Inside the wrapper class, keep your existing agent as an attribute `self.agent = your_existing_agent`.
2. The `ChatAgent` class requires you to implement a [`predict`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ChatAgent.predict) method to handle non-streaming requests.

   `predict` must accept:

   - `messages: list[ChatAgentMessage]`, which is a list of [`ChatAgentMessage`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.types.html#mlflow.types.agent.ChatAgentMessage) each with a role (like "user" or "assistant"), the prompt, and an ID.
   - (Optional) `context: Optional[ChatContext]` and `custom_inputs: Optional[dict]` for extra data.

   ```python
   import uuid

   # input example
   [
     ChatAgentMessage(
       id=str(uuid.uuid4()),  # Generate a unique ID for each message
       role="user",
       content="What's the weather in Paris?"
     )
   ]
   ```

   `predict` must return a [`ChatAgentResponse`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ChatAgent.predict).

   ```python
   import uuid

   # output example
   ChatAgentResponse(
     messages=[
       ChatAgentMessage(
         id=str(uuid.uuid4()),  # Generate a unique ID for each message
         role="assistant",
         content="It's sunny in Paris."
       )
     ]
   )
   ```
3. Convert between formats

   In `predict`, convert the incoming messages from `list[ChatAgentMessage]` into the input format your agent expects.

   After your agent generates a response, convert its output to one or more [`ChatAgentMessage`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.types.html#mlflow.types.agent.ChatAgentMessage) objects and wrap them in a [`ChatAgentResponse`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.types.html#mlflow.types.agent.ChatAgentResponse).

Tip

**Convert LangChain output automatically**

If you are wrapping a LangChain agent, you can use [`mlflow.langchain.output_parsers.ChatAgentOutputParser`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.langchain.html#mlflow.langchain.output_parsers.ChatAgentOutputParser) to automatically convert LangChain outputs into the MLflow `ChatAgentMessage` and `ChatAgentResponse` schema.

The following is a simplified template for converting your agent:

```python
from mlflow.pyfunc import ChatAgent
from mlflow.types.agent import ChatAgentMessage, ChatAgentResponse, ChatAgentChunk
import uuid

class MyWrappedAgent(ChatAgent):
  def __init__(self, agent):
    self.agent = agent

  def predict(self, messages, context=None, custom_inputs=None):
    # Convert messages to your agent's format
    agent_input = ... # build from messages
    agent_output = self.agent.invoke(agent_input)
    # Convert output to ChatAgentMessage
    return ChatAgentResponse(
      messages=[ChatAgentMessage(role="assistant", content=agent_output, id=str(uuid.uuid4()),)]
    )

  def predict_stream(self, messages, context=None, custom_inputs=None):
    # If your agent supports streaming
    for chunk in self.agent.stream(...):
      yield ChatAgentChunk(delta=ChatAgentMessage(role="assistant", content=chunk, id=str(uuid.uuid4())))
```

For complete examples, see the notebooks in the following section.

### `ChatAgent` examples

The following notebooks show how to author streaming and non-streaming `ChatAgents` using the popular libraries OpenAI, LangGraph, and AutoGen.

#### LangGraph

If you are wrapping a LangChain agent, you can use [`mlflow.langchain.output_parsers.ChatAgentOutputParser`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.langchain.html#mlflow.langchain.output_parsers.ChatAgentOutputParser) to automatically convert LangChain outputs into the MLflow `ChatAgentMessage` and `ChatAgentResponse` schema.

#### LangGraph tool-calling agent

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/langgraph-tool-calling-agent.html)

#### OpenAI

#### OpenAI tool-calling agent

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/openai-pyfunc-tool-calling-agent.html)

#### OpenAI Responses API tool-calling agent

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/openai-pyfunc-responses-tool-calling-agent.html)

#### OpenAI chat-only agent

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/openai-pyfunc-simple-agent.html)

#### AutoGen

#### AutoGen tool-calling agent

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/autogen-tool-calling-agent.html)

#### DSPy

#### DSPy chat-only agent

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/dspy-pyfunc-simple-agent.html)

To learn how to expand the capabilities of these agents by adding tools, see [MCPs](<../../12_Unity_Gateway/mcp_tools.md>).

### Streaming ChatAgent responses

Streaming agents deliver responses in a continuous stream of smaller, incremental chunks. Streaming reduces perceived latency and improves user experience for conversational agents.

To author a streaming `ChatAgent`, define a `predict_stream` method that returns a generator that yields `ChatAgentChunk` objects - each `ChatAgentChunk` contains a portion of the response. Read more about ideal `ChatAgent` streaming behavior in the [MLflow docs](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ChatAgent.predict_stream).

The following code shows an example `predict_stream` function, for complete examples of streaming agents, see [ChatAgent examples](#chatagent-examples):

```python
def predict_stream(
  self,
  messages: list[ChatAgentMessage],
  context: Optional[ChatContext] = None,
  custom_inputs: Optional[dict[str, Any]] = None,
) -> Generator[ChatAgentChunk, None, None]:
  # Convert messages to a format suitable for your agent
  request = {"messages": self._convert_messages_to_dict(messages)}

  # Stream the response from your agent
  for event in self.agent.stream(request, stream_mode="updates"):
    for node_data in event.values():
      # Yield each chunk of the response
      yield from (
        ChatAgentChunk(**{"delta": msg}) for msg in node_data["messages"]
      )
```
