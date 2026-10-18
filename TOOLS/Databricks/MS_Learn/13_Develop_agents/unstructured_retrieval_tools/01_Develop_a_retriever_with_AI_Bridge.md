---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/unstructured_retrieval_tools/01_Develop_a_retriever_with_AI_Bridge"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect agents to unstructured data - Develop a retriever with AI Bridge (recommended)

[← overview](<_index.md>) · [Query a vector search index outside Databricks →](<02_Query_a_vector_search_index_outsid.md>) · section 1/7 of [Connect agents to unstructured data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Use Custom Agents to create agent tools to query unstructured data sources, such as a document corpus, using AI Search indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For new Python agents that query Azure Databricks AI Search indexes, Azure Databricks recommends [AI Bridge](https://github.com/databricks/databricks-ai-bridge). Use `VectorSearchRetrieverTool` from [`databricks-langchain`](https://api-docs.databricks.com/python/databricks-ai-bridge/latest/databricks_langchain.html#databricks_langchain.VectorSearchRetrieverTool) or [`databricks-openai`](https://api-docs.databricks.com/python/databricks-ai-bridge/latest/databricks_openai.html#databricks_openai.VectorSearchRetrieverTool) to expose an index as an agent tool.

Before running these examples, [sign in to your workspace](<../use_mcp_tools/_index.md>) and choose an [AI Search index](<../create_ai_search/_index.md>) that you can query. Replace the example index name with its three-part name. The first examples use Azure Databricks managed embeddings and a model endpoint that supports tool calling.

Run the installation commands in a terminal. In a notebook, use `%pip` instead of `pip` and restart Python after installation.

### LangChain/LangGraph

Install the latest version of [`databricks-langchain`](https://api-docs.databricks.com/python/databricks-ai-bridge/latest/databricks_langchain.html) and LangGraph:

```bash
pip install --upgrade databricks-langchain langgraph
```

Create a retriever tool and give it a description that tells the agent when to search. This example tests retrieval directly, then runs an agent that can call the tool and use its results.

```python
from databricks_langchain import VectorSearchRetrieverTool, ChatDatabricks
from langgraph.prebuilt import create_react_agent

vs_tool = VectorSearchRetrieverTool(
    index_name="catalog.schema.my_databricks_docs_index",
    tool_name="databricks_docs_retriever",
    tool_description="Search Databricks documentation to answer product questions.",
)
print(vs_tool.invoke("What is Databricks Agent Framework?"))

agent = create_react_agent(
    ChatDatabricks(endpoint="databricks-claude-sonnet-4-5"),
    tools=[vs_tool],
)
result = agent.invoke({"messages": [{
    "role": "user",
    "content": "Search the documentation and explain Databricks Agent Framework.",
}]})
for message in result["messages"]:
    print(message)
```

Check the printed conversation for a tool call, retrieved documents, and an answer based on those documents.

For scenarios that use either direct-access indexes or Delta Sync indexes using self-managed embeddings, you must configure the [`VectorSearchRetrieverTool`](https://api-docs.databricks.com/python/databricks-ai-bridge/latest/databricks_langchain.html#databricks_langchain.VectorSearchRetrieverTool) and specify a custom embedding model and text column. See [options for providing embeddings](<../ai_search/02_Options_for_providing_vector_embed.md#options-for-providing-vector-embeddings>).

The following example shows you how to configure a `VectorSearchRetrieverTool` with `columns` and `embedding` keys.

```python
from databricks_langchain import VectorSearchRetrieverTool
from databricks_langchain import DatabricksEmbeddings

embedding_model = DatabricksEmbeddings(
    endpoint="databricks-bge-large-en",
)

vs_tool = VectorSearchRetrieverTool(
  index_name="catalog.schema.index_name", # Index name in the format 'catalog.schema.index'
  num_results=5, # Max number of documents to return
  columns=["primary_key", "text_column"], # List of columns to include in the search
  filters={"text_column LIKE": "Databricks"}, # Filters to apply to the query
  query_type="ANN", # Query type ("ANN" or "HYBRID").
  tool_name="databricks_docs_retriever", # Used by the LLM to understand the purpose of the tool
  tool_description="Purpose of the tool", # Used by the LLM to understand the purpose of the tool
  text_column="text_column", # Specify text column for embeddings. Required for direct-access index or delta-sync index with self-managed embeddings.
  embedding=embedding_model # The embedding model. Required for direct-access index or delta-sync index with self-managed embeddings.
)
```

For additional details, see the [API docs](https://api-docs.databricks.com/python/databricks-ai-bridge/latest/databricks_langchain.html#databricks_langchain.VectorSearchRetrieverTool) for `VectorSearchRetrieverTool`.

### OpenAI

Install the latest version of [`databricks-openai`](https://api-docs.databricks.com/python/databricks-ai-bridge/latest/databricks_openai.html):

```bash
pip install --upgrade databricks-openai
```

This example uses the OpenAI-compatible Azure Databricks client. It executes the model's tool calls and returns the retrieved documents to the model.

```python
import json
from databricks_openai import DatabricksOpenAI, VectorSearchRetrieverTool

client = DatabricksOpenAI()
dbvs_tool = VectorSearchRetrieverTool(
    index_name="catalog.schema.my_databricks_docs_index",
    tool_name="databricks_docs_retriever",
    tool_description="Search Databricks documentation to answer product questions.",
)
messages = [{
    "role": "user",
    "content": "Search the documentation and explain Databricks Agent Framework.",
}]

for _ in range(10):
    response = client.chat.completions.create(
        model="databricks-claude-sonnet-4-5",
        messages=messages,
        tools=[dbvs_tool.tool],
    )
    message = response.choices[0].message
    messages.append(message.model_dump(exclude_none=True))
    if not message.tool_calls:
        print(message.content)
        break
    for call in message.tool_calls:
        if call.function.name != dbvs_tool.tool["function"]["name"]:
            raise ValueError(f"Unknown tool: {call.function.name}")
        args = json.loads(call.function.arguments)
        documents = dbvs_tool.execute(**args, openai_client=client)
        print(documents)
        messages.append({
            "role": "tool",
            "tool_call_id": call.id,
            "content": json.dumps(documents),
        })
else:
    raise RuntimeError("The agent reached the tool-calling limit.")
```

For scenarios that use either direct-access indexes or Delta Sync indexes using self-managed embeddings, you must configure the [`VectorSearchRetrieverTool`](https://api-docs.databricks.com/python/databricks-ai-bridge/latest/databricks_openai.html#databricks_openai.VectorSearchRetrieverTool) and specify a custom embedding model and text column. See [options for providing embeddings](<../ai_search/02_Options_for_providing_vector_embed.md#options-for-providing-vector-embeddings>).

The following example shows you how to configure a `VectorSearchRetrieverTool` with `columns` and `embedding` keys.

```python
from databricks_openai import VectorSearchRetrieverTool

vs_tool = VectorSearchRetrieverTool(
    index_name="catalog.schema.index_name", # Index name in the format 'catalog.schema.index'
    num_results=5, # Max number of documents to return
    columns=["primary_key", "text_column"], # List of columns to include in the search
    filters={"text_column LIKE": "Databricks"}, # Filters to apply to the query
    query_type="ANN", # Query type ("ANN" or "HYBRID").
    tool_name="databricks_docs_retriever", # Used by the LLM to understand the purpose of the tool
    tool_description="Purpose of the tool", # Used by the LLM to understand the purpose of the tool
    text_column="text_column", # Specify text column for embeddings. Required for direct-access index or delta-sync index with self-managed embeddings.
    embedding_model_name="databricks-bge-large-en" # The embedding model. Required for direct-access index or delta-sync index with self-managed embeddings.
)
```

When using a Azure Databricks embedding endpoint, pass `openai_client=client` to `vs_tool.execute()`, as in the agent loop above. Use the same embedding model that created the index vectors.

For additional details, see the [API docs](https://api-docs.databricks.com/python/databricks-ai-bridge/latest/databricks_openai.html#databricks_openai.VectorSearchRetrieverTool) for `VectorSearchRetrieverTool`.

After testing the retriever, add it to your [custom agent](<../author_agent/_index.md>).
