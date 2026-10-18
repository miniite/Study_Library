---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_legacy_schema/02_Author_a_legacy_ChatModel_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-legacy-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Legacy input and output agent schema (Model Serving) - Author a legacy ChatModel agent

[← Author a legacy ChatAgent agent](<01_Author_a_legacy_ChatAgent_agent.md>) · [overview ↑](<_index.md>) · section 2/2 of [Legacy input and output agent schema (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - The agent schemas ChatAgent, ChatModel, SplitChatMessageRequest, and StringResponse have been deprecated. If you use any of these legacy schemas, Databricks recommends migrating to the ResponsesAgent schema.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-legacy-schema](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-legacy-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Databricks recommends the `ChatAgent` interface for creating agents or AI apps. To migrate from ChatModel to ChatAgent, see [MLflow documentation - Migrate from ChatModel to ChatAgent](https://mlflow.org/docs/latest/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ChatAgent:%7E:text=Migrating%20from%20ChatModel%20to%20ChatAgent).

[`ChatModel`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html?highlight=chatagent#mlflow.pyfunc.ChatModel) is a legacy agent authoring interface in MLflow that extends OpenAI's ChatCompletion schema, allowing you to maintain compatibility
with platforms supporting the ChatCompletion standard while adding custom functionality. See [MLflow: Getting Started with ChatModel](https://mlflow.org/docs/latest/llms/chat-model-intro/index.html) for additional details.

Authoring your agent as a subclass of [mlflow.pyfunc.ChatModel](https://mlflow.org/docs/latest/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ChatModel) provides the following benefits:

- Enables streaming agent output when invoking a served agent (bypassing `{stream: true}` in the request body).
- Automatically enables AI Gateway inference tables when your agent is served, providing access to enhanced request log metadata, such as the requester name.

  Warning

  Request logs and assessment logs are deprecated and will be removed in a future release. See [request logs and assessment logs deprecation](<../request_assessment_logs/_index.md>) for migration guidance.
- Allows you to write agent code compatible with the ChatCompletion schema using typed Python classes.
- MLflow automatically infers a chat completion-compatible signature when logging the agent, even without an `input_example`. This simplifies the process of registering and deploying the agent. See [Infer Model Signature during logging](<../log_agent/_index.md>).

The following code is best run in a Databricks notebook. Notebooks provide a convenient environment for developing, testing, and iterating on your agent.

The `MyAgent` class extends `mlflow.pyfunc.ChatModel`, implementing the required [`predict`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html?highlight=chatagent#mlflow.pyfunc.ChatModel.predict) method. This ensures compatibility with Custom Agents.

The class also includes the optional methods `_create_chat_completion_chunk` and `predict_stream` to handle streaming outputs.

```python
# Install a pinned version of mlflow
%pip install -U mlflow==2.20.2
dbutils.library.restartPython()
```

```python
import re
from typing import Optional, Dict, List, Generator
from mlflow.pyfunc import ChatModel
from mlflow.types.llm import (
  # Non-streaming helper classes
  ChatCompletionRequest,
  ChatCompletionResponse,
  ChatCompletionChunk,
  ChatMessage,
  ChatChoice,
  ChatParams,
  # Helper classes for streaming agent output
  ChatChoiceDelta,
  ChatChunkChoice,
)

class MyAgent(ChatModel):
  """
  Defines a custom agent that processes ChatCompletionRequests
  and returns ChatCompletionResponses.
  """
  def predict(self, context, messages: list[ChatMessage], params: ChatParams) -> ChatCompletionResponse:
    last_user_question_text = messages[-1].content
    response_message = ChatMessage(
      role="assistant",
      content=(
        f"I will always echo back your last question. Your last question was: {last_user_question_text}. "
      )
    )
    return ChatCompletionResponse(
      choices=[ChatChoice(message=response_message)]
    )

  def _create_chat_completion_chunk(self, content) -> ChatCompletionChunk:
    """Helper for constructing a ChatCompletionChunk instance for wrapping streaming agent output"""
    return ChatCompletionChunk(
      choices=[ChatChunkChoice(
        delta=ChatChoiceDelta(
          role="assistant",
          content=content
        )
      )]
    )

  def predict_stream(
    self, context, messages: List[ChatMessage], params: ChatParams
  ) -> Generator[ChatCompletionChunk, None, None]:
    last_user_question_text = messages[-1].content
    yield self._create_chat_completion_chunk(f"Echoing back your last question, word by word.")
    for word in re.findall(r"\S+\s*", last_user_question_text):
      yield self._create_chat_completion_chunk(word)

agent = MyAgent()
model_input = ChatCompletionRequest(
  messages=[ChatMessage(role="user", content="What is Databricks?")]
)
response = agent.predict(context=None, messages=model_input.messages, params=None)
print(response)
```

While you define the agent class `MyAgent` in one notebook, we recommend creating a separate driver notebook. The driver notebook logs the agent to Model Registry and deploys the agent using Model Serving.

This separation follows the workflow recommended by Databricks for logging models using MLflow's Models from Code methodology.

## SplitChatMessageRequest input schema (deprecated)

`SplitChatMessagesRequest` allows you to pass the current query and history separately as agent input.

```python
  question = {
    "query": "What is MLflow",
    "history": [
      {
        "role": "user",
        "content": "What is Retrieval-augmented Generation?"
      },
      {
        "role": "assistant",
        "content": "RAG is"
      }
    ]
  }
```

## StringResponse output schema (deprecated)

`StringResponse` allows you to return the agent's response as an object with a single string `content` field:

```
{"content": "This is an example string response"}
```
