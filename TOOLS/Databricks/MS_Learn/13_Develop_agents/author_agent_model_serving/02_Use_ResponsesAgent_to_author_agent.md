---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/author_agent_model_serving/02_Use_ResponsesAgent_to_author_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Author an agent and deploy it on Model Serving - Use `ResponsesAgent` to author agents

[← Requirements](<01_Requirements.md>) · [What if I already have an agent? →](<03_What_if_I_already_have_an_agent.md>) · section 2/6 of [Author an agent and deploy it on Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Author an agent in Python, using Custom Agents and popular agent authoring libraries like LangGraph, PyFunc, and OpenAI. Deploy the Agent to Model Serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends the MLflow interface [`ResponsesAgent`](https://mlflow.org/docs/latest/genai/serving/responses-agent) to create production-grade agents. `ResponsesAgent` lets you build agents with any third-party framework, then integrate it with Databricks AI features for robust logging, tracing, evaluation, deployment, and monitoring capabilities.

The `ResponsesAgent` schema is compatible with the OpenAI `Responses` schema. To learn more about OpenAI `Responses`, see [OpenAI: Responses vs. ChatCompletion](https://platform.openai.com/docs/guides/responses-vs-chat-completions).

Note

The older [`ChatAgent`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html?highlight=chatagent#mlflow.pyfunc.ChatAgent) interface is still supported on Databricks. However, for new agents, Databricks recommends using the latest version of MLflow and the `ResponsesAgent` interface.

See [Legacy input and output agent schema (Model Serving)](<../agent_legacy_schema/_index.md>).

![ResponsesAgent easily wraps existing agents for Databricks compatibility.](<../../_media/responses_agent_overview_87d0ea_a02ab8.svg>)

`ResponsesAgent` provides the following benefits:

- Advanced agent capabilities

  - **Multi-agent support**
  - **Streaming output**: Stream the output in smaller chunks.
  - **Comprehensive tool-calling message history**: Return multiple messages, including intermediate tool-calling messages, for improved quality and conversation management.
  - **Tool-calling confirmation support**
  - **Long-running tool support**
- Streamlined development, deployment, and monitoring

  - **Author agents using any framework**: Wrap any existing agent using the `ResponsesAgent` interface to get out-of-the-box compatibility with AI Playground, Agent Evaluation, and Agent Monitoring.
  - **Typed authoring interfaces**: Write agent code using typed Python classes, benefiting from IDE and notebook autocomplete.
  - **Automatic signature inference**: MLflow automatically infers `ResponsesAgent` signatures when logging an agent, simplifying registration and deployment. See [Infer Model Signature during logging](<../log_agent/_index.md>).
  - **Automatic tracing**: MLflow automatically traces your `predict` and `predict_stream` functions, aggregating streamed responses for easier evaluation and display.
  - **AI Gateway-enhanced inference tables**: AI Gateway inference tables are automatically enabled for deployed agents, providing access to detailed request log metadata.

To learn how to create a `ResponsesAgent`, see the examples in the following section and [MLflow documentation - ResponsesAgent for Model Serving](https://mlflow.org/docs/latest/genai/serving/responses-agent).

### `ResponsesAgent` examples

The following notebooks show how to author streaming and non-streaming `ResponsesAgent` using popular libraries. To learn how to expand the capabilities of these agents, see [MCPs](<../../12_Unity_Gateway/mcp_tools.md>).

#### OpenAI

#### OpenAI simple chat agent using Databricks-hosted models

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow3/simple-agent-mlflow3.html)

#### OpenAI MCP tool-calling agent

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/openai-mcp-tool-calling-agent.html)

#### OpenAI tool-calling agent using Databricks-hosted models

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/responses-agent-fmapi.html)

#### OpenAI tool-calling agent using OpenAI-hosted models

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/responses-agent-openai.html)

#### LangGraph

#### LangGraph MCP tool-calling agent

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/langgraph-mcp-tool-calling-agent.html)

#### DSPy

#### DSPy single-turn tool-calling agent

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/responses-agent-dspy.html)

### Multi-agent example

To learn how to create a multi-agent system, see [Use Genie in multi-agent systems (Model Serving)](<../multi_agent_genie.md>).

### Stateful agent example

To learn how to create stateful agents with short-term and long-term memory using Lakebase as a memory store, see [Agent memory (Model Serving)](<../stateful_agents_model_serving/_index.md>).

### Non-conversational agent example

Unlike conversational agents that manage multi-turn dialogues, non-conversational agents focus on executing well-defined tasks efficiently. This streamlined architecture enables higher throughput for independent requests.

To learn how to create a non-conversational agent, see [Non-conversational AI agents using MLflow](<../non_conversational_agents/_index.md>).
