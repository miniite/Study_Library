---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/track_prompts_app_versions/02_Step_2_Create_an_application_with"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/track-prompts-app-versions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track prompt versions alongside application versions - Step 2: Create an application with versioning enabled that uses the prompt

[← Prerequisites + Step 1: Create a prompt in the registry](<01_Prerequisites_Step_1_Create_a_prom.md>) · [Step 4: Update the prompt and track the change →](<03_Step_4_Update_the_prompt_and_track.md>) · section 2/5 of [Track prompt versions alongside application versions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to integrate prompts from the MLflow Prompt Registry into your agents and automatically track lineage with LoggedModels
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/track-prompts-app-versions](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/track-prompts-app-versions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Now let's create an agent that loads and uses this prompt from the registry. We'll use `mlflow.set_active_model()` to track the application version.

When you call [`mlflow.set_active_model()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html?highlight=set_active#mlflow.set_active_model), MLflow creates a [`LoggedModel`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html?highlight=loggedmodel#mlflow.entities.LoggedModel) that serves as a metadata hub for your application version. This LoggedModel doesn't store your actual application code - instead, it acts as a central record that links to your external code (like a Git commit), configuration parameters, and automatically tracks which prompts from the registry your application uses.

1. Initialize an OpenAI client to connect to either Databricks-hosted LLMs or LLMs hosted by OpenAI.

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
2. Define your application with versioning:

   ```python
   import subprocess

   # Define your application and its version identifier
   app_name = "customer_support_agent"

   # Get current git commit hash for versioning
   try:
       git_commit = (
           subprocess.check_output(["git", "rev-parse", "HEAD"])
           .decode("ascii")
           .strip()[:8]
       )
       version_identifier = f"git-{git_commit}"
   except subprocess.CalledProcessError:
       version_identifier = "local-dev"  # Fallback if not in a git repo
   logged_model_name = f"{app_name}-{version_identifier}"

   # Set the active model context - this creates a LoggedModel that represents this version of your application
   active_model_info = mlflow.set_active_model(name=logged_model_name)
   print(
       f"Active LoggedModel: '{active_model_info.name}', Model ID: '{active_model_info.model_id}'"
   )

   # Log application parameters
   # These parameters help you track the configuration of this app version
   app_params = {
       "llm": model_name,
       "temperature": 0.7,
       "max_tokens": 500
   }
   mlflow.log_model_params(model_id=active_model_info.model_id, params=app_params)

   # Load the prompt from the registry
   # NOTE: Loading the prompt AFTER calling set_active_model() is what enables
   # automatic lineage tracking between the prompt version and the LoggedModel
   prompt = mlflow.genai.load_prompt(f"prompts:/{uc_schema}.{prompt_name}/1")
   print(f"Loaded prompt version {prompt.version}")

   # Use the trace decorator to capture the application's entry point
   # Each trace created by this function is automatically linked to the LoggedModel (application version) we set above. In turn, the LoggedModel is linked to the prompt version that was loaded from the registry
   @mlflow.trace
   def customer_support_app(company_name: str, topic: str, question: str):
       # Format the prompt with variables
       formatted_prompt = prompt.format(
           company_name=company_name,
           topic=topic,
           question=question
       )

       # Call the LLM
       response = client.chat.completions.create(
           model=model_name,  # Replace with your model
           messages=[
               {
                   "role": "user",
                   "content": formatted_prompt,
               },
           ],
           temperature=0.7,
           max_tokens=500
       )
       return response.choices[0].message.content

   # Test the application
   result = customer_support_app(
       company_name="TechCorp",
       topic="billing",
       question="I was charged twice for my subscription last month. Can you help?"
   )
   print(f"\nResponse: {result}")
   ```

## Step 3: View automatic lineage in the UI

When you use prompts from the registry in an application that has an active model set, MLflow automatically tracks the relationship between the prompt version and the application version.

Navigate to your experiment in the MLflow Experiment UI. On the Experiment page, click the **Versions** tab. The prompt version appears in the table as shown.

![Versions tab of experiment with prompt version.](<../../_media/prompt_version_087b10_130772.png>)
