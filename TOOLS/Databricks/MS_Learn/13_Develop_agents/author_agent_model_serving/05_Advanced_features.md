---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/author_agent_model_serving/05_Advanced_features"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Author an agent and deploy it on Model Serving - Advanced features

[← Streaming responses](<04_Streaming_responses.md>) · [Deployment considerations →](<06_Deployment_considerations.md>) · section 5/6 of [Author an agent and deploy it on Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Author an agent in Python, using Custom Agents and popular agent authoring libraries like LangGraph, PyFunc, and OpenAI. Deploy the Agent to Model Serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Custom inputs and outputs

Some scenarios might require additional agent inputs, such as `client_type` and `session_id`, or outputs like retrieval source links that should not be included in the chat history for future interactions.

For these scenarios, MLflow [`ResponsesAgent`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ResponsesAgent) natively supports the fields `custom_inputs` and `custom_outputs`. You can access the custom inputs via `request.custom_inputs` in all examples linked above in [ResponsesAgent Examples](#examples).

Warning

The [Agent Evaluation review app](<../human_feedback.md>) does not support rendering traces for agents with additional input fields.

See the following notebooks to learn how to set custom inputs and outputs.

#### Provide `custom_inputs` in the AI Playground and review app

If your agent accepts additional inputs using the `custom_inputs` field, you can manually provide these inputs in both the [AI Playground](<../../04_Get_started_tutorials/gen_ai_llm_agent.md>) and the [review app](<../human_feedback.md>).

1. In either the AI Playground or the Agent Review App, select the gear icon ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>).
2. Enable **custom\_inputs**.
3. Provide a JSON object that matches your agent's defined input schema.

   ![Provide custom_inputs in the AI playground.](<../../_media/playground_custom_input_821654_4b7bc1.png>)

### Specify custom retriever schemas

Agents commonly use retrievers to find and query unstructured data from AI Search indexes. For example retriever tools, see [Connect agents to unstructured data](<../unstructured_retrieval_tools/_index.md>).

Trace these retrievers within your agent with [MLflow RETRIEVER spans](https://mlflow.org/docs/latest/genai/tracing/concepts/span/#retriever-spans) to enable Databricks product features, including:

- Automatically displaying links to retrieved source documents in the AI Playground UI
- Automatically running retrieval groundedness and relevance judges in Agent Evaluation

Note

Databricks recommends using retriever tools provided by Databricks AI Bridge packages like `databricks_langchain.VectorSearchRetrieverTool` and `databricks_openai.VectorSearchRetrieverTool` because they already conform to the MLflow retriever schema. See [Develop a retriever with AI Bridge (recommended)](<../unstructured_retrieval_tools/_index.md>).

If your agent includes retriever spans with a custom schema, call [`mlflow.models.set_retriever_schema`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.models.html#mlflow.models.set_retriever_schema) when you define your agent in code. This maps your retriever's output columns to MLflow's expected fields (`primary_key`, `text_column`, `doc_uri`).

```python
import mlflow
# Define the retriever's schema by providing your column names
# For example, the following call specifies the schema of a retriever that returns a list of objects like
# [
#     {
#         'document_id': '9a8292da3a9d4005a988bf0bfdd0024c',
#         'chunk_text': 'MLflow is the largest open source AI engineering platform for agents, LLMs, and ML models...',
#         'doc_uri': 'https://mlflow.org/docs/latest/index.html',
#         'title': 'MLflow: The Largest Open Source AI Engineering Platform'
#     },
#     {
#         'document_id': '7537fe93c97f4fdb9867412e9c1f9e5b',
#         'chunk_text': 'A great way to get started with MLflow is to use the autologging feature. Autologging automatically logs your model...',
#         'doc_uri': 'https://mlflow.org/docs/latest/getting-started/',
#         'title': 'Getting Started with MLflow'
#     },
# ...
# ]
mlflow.models.set_retriever_schema(
    # Specify the name of your retriever span
    name="mlflow_docs_vector_search",
    # Specify the output column name to treat as the primary key (ID) of each retrieved document
    primary_key="document_id",
    # Specify the output column name to treat as the text content (page content) of each retrieved document
    text_column="chunk_text",
    # Specify the output column name to treat as the document URI of each retrieved document
    doc_uri="doc_uri",
    # Specify any other columns returned by the retriever
    other_columns=["title"],
)
```

Note

The `doc_uri` column is especially important when evaluating the retriever's performance. `doc_uri` is the main identifier for documents returned by the retriever, allowing you to compare them against ground truth evaluation sets. See [Evaluation dataset reference](<../eval_datasets/_index.md>).
