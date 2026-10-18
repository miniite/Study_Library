---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/label_existing_traces/03_Step_1_Create_an_app_with_tracing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable experts and collaborators to label traces - Step 1: Create an app with tracing

[← Prerequisites](<02_Prerequisites.md>) · [Step 2: Define labeling schemas →](<04_Step_2_Define_labeling_schemas.md>) · section 3/8 of [Enable experts and collaborators to label traces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Use the MLflow Review App to have domain experts review and label existing agent traces, collecting structured feedback and ground-truth expectations for evaluation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you can collect feedback, you must have traces logged from your agent. These traces capture the inputs, outputs, and intermediate steps of your application's execution, including any tool calls or retriever actions.

Below is an example of how you might log traces. This example includes a fake retriever so we can illustrate how the retrieved documents in the traces are rendered in the Review App. See [Review App content rendering](#rendering) for more information about how Review App renders traces.

1. Initialize an OpenAI client to connect to either Azure Databricks-hosted LLMs or LLMs hosted by OpenAI.

   ### Databricks-hosted LLMs

   Use `databricks-openai` to get an OpenAI client that connects to Databricks-hosted LLMs. Select a model from the [available foundation models](<../../12_Unity_Gateway/supported_models/_index.md>).

   ```python
   import mlflow
   from databricks_openai import DatabricksOpenAI
   from mlflow.entities.trace_location import UnityCatalog

   # Enable MLflow's autologging to instrument your application with Tracing
   mlflow.openai.autolog()

   # Set up MLflow tracking to Databricks
   mlflow.set_tracking_uri("databricks")
   mlflow.set_experiment(
       experiment_name="/Shared/docs-demo",
       trace_location=UnityCatalog(
           catalog_name="<UC_CATALOG_NAME>",
           schema_name="<UC_SCHEMA_NAME>",
           table_prefix="<UC_TABLE_PREFIX>",
       ),
   )

   # Create an OpenAI client that is connected to Databricks-hosted LLMs
   client = DatabricksOpenAI()

   # Select an LLM
   model_name = "databricks-claude-sonnet-4-6"
   ```

   ### OpenAI-hosted LLMs

   Use the native OpenAI SDK to connect to OpenAI-hosted models. Select a model from the [available OpenAI models](https://platform.openai.com/docs/models).

   ```python
   import mlflow
   import os
   import openai
   from mlflow.entities.trace_location import UnityCatalog

   # Ensure your OPENAI_API_KEY is set in your environment
   # os.environ["OPENAI_API_KEY"] = "<YOUR_API_KEY>" # Uncomment and set if not globally configured

   # Enable auto-tracing for OpenAI
   mlflow.openai.autolog()

   # Set up MLflow tracking to Databricks
   mlflow.set_tracking_uri("databricks")
   mlflow.set_experiment(
       experiment_name="/Shared/docs-demo",
       trace_location=UnityCatalog(
           catalog_name="<UC_CATALOG_NAME>",
           schema_name="<UC_SCHEMA_NAME>",
           table_prefix="<UC_TABLE_PREFIX>",
       ),
   )

   # Create an OpenAI client connected to OpenAI SDKs
   client = openai.OpenAI()

   # Select an LLM
   model_name = "gpt-4o-mini"
   ```
2. Define your application:

   ```python
   from mlflow.entities import Document
   from typing import List, Dict

   # Spans of type RETRIEVER are rendered in the Review App as documents.
   @mlflow.trace(span_type="RETRIEVER")
   def retrieve_docs(query: str) -> List[Document]:
    normalized_query = query.lower()
    if "john doe" in normalized_query:
        return [
            Document(
                id="conversation_123",
                page_content="John Doe mentioned issues with login on July 10th. Expressed interest in feature X.",
                metadata={"doc_uri": "http://domain.com/conversations/123"},
            ),
            Document(
                id="conversation_124",
                page_content="Follow-up call with John Doe on July 12th. Login issue resolved. Discussed pricing for feature X.",
                metadata={"doc_uri": "http://domain.com/conversations/124"},
            ),
        ]
    else:
        return [
            Document(
                id="ticket_987",
                page_content="Acme Corp raised a critical P0 bug regarding their main dashboard on July 15th.",
                metadata={"doc_uri": "http://domain.com/tickets/987"},
            )
        ]

   # Sample app to review traces from
   @mlflow.trace
   def my_app(messages: List[Dict[str, str]]):
    # 1. Retrieve conversations based on the last user message
    last_user_message_content = messages[-1]["content"]
    retrieved_documents = retrieve_docs(query=last_user_message_content)
    retrieved_docs_text = "\n".join([doc.page_content for doc in retrieved_documents])

    # 2. Prepare messages for the LLM
    messages_for_llm = [
        {"role": "system", "content": "You are a helpful assistant!"},
        {
            "role": "user",
            "content": f"Additional retrieved context:\n{retrieved_docs_text}\n\nNow, please provide the one-paragraph summary based on the user's request {last_user_message_content} and this retrieved context.",
        },
    ]

    # 3. Call LLM to generate the summary
    return client.chat.completions.create(
        model=model_name,  # This example uses :re[DB] hosted claude-sonnet-4-5. If you provide your own OpenAI credentials, replace with a valid OpenAI model e.g., gpt-4o, etc.
        messages=messages_for_llm,
    )
   ```
