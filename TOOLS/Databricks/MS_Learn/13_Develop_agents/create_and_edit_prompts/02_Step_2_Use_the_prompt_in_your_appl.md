---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_and_edit_prompts/02_Step_2_Use_the_prompt_in_your_appl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/create-and-edit-prompts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and edit prompts - Step 2: Use the prompt in your application

[← Prerequisites + Step 1. Create a new prompt](<01_Prerequisites_Step_1_Create_a_new.md>) · [Step 3. Edit the prompt →](<03_Step_3_Edit_the_prompt.md>) · section 2/3 of [Create and edit prompts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to create new prompts and manage versions in the MLflow Prompt Registry using the UI and Python SDK
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/create-and-edit-prompts](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/create-and-edit-prompts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following steps create a simple application that uses your prompt template using the Python SDK.

### Load the prompt from the registry

```python
# Load a specific version using URI syntax
prompt = mlflow.genai.load_prompt(name_or_uri=f"prompts:/{uc_schema}.{prompt_name}/1")

# Alternative syntax without URI
prompt = mlflow.genai.load_prompt(name_or_uri=f"{uc_schema}.{prompt_name}", version="1")
```

### Use the prompt in your application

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
2. Define your application:

   ```python
   # Use the trace decorator to capture the application's entry point
   @mlflow.trace
   def my_app(content: str, num_sentences: int):
       # Format with variables
       formatted_prompt = prompt.format(
           content=content,
           num_sentences=num_sentences
       )

       response = client.chat.completions.create(
           model=model_name,  # This example uses a Databricks hosted LLM. You can replace this with any AI Gateway or Model Serving endpoint, or with a valid OpenAI model like gpt-4o.
           messages=[
               {
                   "role": "system",
                   "content": "You are a helpful assistant.",
               },
               {
                   "role": "user",
                   "content": formatted_prompt,
               },
           ],
       )
       return response.choices[0].message.content

   result = my_app(content="This guide shows you how to integrate prompts from the MLflow Prompt Registry into your agents. You'll learn to load prompts, format them with dynamic data, and ensure complete lineage by linking prompt versions to your MLflow Models.", num_sentences=1)
   print(result)
   ```
