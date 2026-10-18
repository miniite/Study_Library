---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/labeling_sessions/04_Add_traces_to_sessions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage labeling sessions - Add traces to sessions

[← Manage labeling sessions](<03_Manage_labeling_sessions.md>) · [Retrieve feedback responses →](<05_Retrieve_feedback_responses.md>) · section 4/8 of [Create and manage labeling sessions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - MLflow labeling sessions organize a set of traces for domain experts to review in the Review App, so you can collect expert feedback and curate evaluation datasets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you create a session, you must add traces to it for expert review. You can do this using the UI or the `add_traces()` API. For API details, see [`mlflow.genai.LabelingSession.add_traces`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.LabelingSession.add_traces).

Note

For details on how traces are rendered and displayed to labelers in the Review App UI, including how different data types (dictionaries, OpenAI messages, tool calls) are presented, see [Review App content rendering](<../label_existing_traces/_index.md>).

### Add traces using the UI

To add traces to a labeling session:

1. In the Databricks workspace, in the left sidebar, click **Experiments**.
2. Click the name of your experiment to open it.
3. Click **Traces** in the sidebar.
4. Select the traces you want to add by checking the box to the left of the Trace ID.

   ![Video showing how to select a trace by clicking the box to its left.](<../../_media/select_trace_845f69_41cf27.gif>)
5. From the **Actions** drop-down menu, select **Add to labeling session**.

   ![Actions drop-down menu with add to labeling session selected.](<../../_media/actions_menu_c7a60a_016377.png>)

   A dialog appears showing existing labeling sessions for the experiment.

   ![Add traces dialog with labeling session.](<../../_media/add_traces_dialog_fff95f_74ba30.png>)
6. In the dialog, click **Export** next to the labeling session that you want to add the traces to, then click **Done**.

### Add traces from search results

1. Initialize an OpenAI client to connect to either Databricks-hosted LLMs or LLMs hosted by OpenAI.

   #### Databricks-hosted LLMs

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

   #### OpenAI-hosted LLMs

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
2. Create sample traces and add them to a labeling session:

   ```python
   import mlflow.genai.labeling as labeling

   # First, create some sample traces with a simple app
   @mlflow.trace
   def support_app(question: str):
    """Simple support app that generates responses"""
    mlflow.update_current_trace(tags={"test_tag": "C001"})
    response = client.chat.completions.create(
        model=model_name,  # This example uses Databricks hosted Claude 3.5 Sonnet. If you provide your own OpenAI credentials, replace with a valid OpenAI model e.g., gpt-4o, etc.
        messages=[
            {"role": "system", "content": "You are a helpful customer support agent."},
            {"role": "user", "content": question},
        ],
    )
    return {"response": response.choices[0].message.content}

   # Generate some sample traces
   with mlflow.start_run():
    # Create traces with negative feedback for demonstration
    support_app("My order is delayed")

    support_app("I can't log into my account")

   # Now search for traces to label
   traces_df = mlflow.search_traces(
    filter_string="tags.test_tag = 'C001'", max_results=50
   )

   # Create session and add traces
   session = labeling.create_labeling_session(
    name="negative_feedback_review",
    assigned_users=["quality_expert@company.com"],
    label_schemas=["response_quality", "expected_facts"]
   )

   # Add traces from search results
   session.add_traces(traces_df)
   print(f"Added {len(traces_df)} traces to session")
   ```

### Add individual trace objects

1. Initialize an OpenAI client to connect to either Databricks-hosted LLMs or LLMs hosted by OpenAI.

   #### Databricks-hosted LLMs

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

   #### OpenAI-hosted LLMs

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
2. Create and add individual trace objects to a labeling session:

   ```python
   import mlflow.genai.labeling as labeling

   # Set up the app to generate traces
   @mlflow.trace
   def support_app(question: str):
    """Simple support app that generates responses"""
    mlflow.update_current_trace(tags={"test_tag": "C001"})
    response = client.chat.completions.create(
        model=model_name,  # This example uses Databricks hosted Claude 3.5 Sonnet. If you provide your own OpenAI credentials, replace with a valid OpenAI model e.g., gpt-4o, etc.
        messages=[
            {"role": "system", "content": "You are a helpful customer support agent."},
            {"role": "user", "content": question},
        ],
    )
    return {"response": response.choices[0].message.content}

   # Generate specific traces for edge cases
   with mlflow.start_run() as run:
    # Create traces for specific scenarios
    support_app("What's your refund policy?")
    trace_id_1 = mlflow.get_last_active_trace_id()

    support_app("How do I cancel my subscription?")
    trace_id_2 = mlflow.get_last_active_trace_id()

    support_app("The website is down")
    trace_id_3 = mlflow.get_last_active_trace_id()

   # Get the trace objects
   trace1 = mlflow.get_trace(trace_id_1)
   trace2 = mlflow.get_trace(trace_id_2)
   trace3 = mlflow.get_trace(trace_id_3)

   # Create session and add traces
   session = labeling.create_labeling_session(
    name="negative_feedback_review",
    assigned_users=["name@databricks.com"],
    label_schemas=["response_quality", schemas.EXPECTED_FACTS],
   )

   # Add individual traces
   session.add_traces([trace1, trace2, trace3])
   ```
