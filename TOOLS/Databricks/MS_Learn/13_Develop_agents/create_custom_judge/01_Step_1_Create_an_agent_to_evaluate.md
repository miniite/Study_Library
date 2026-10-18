---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_custom_judge/01_Step_1_Create_an_agent_to_evaluate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-judge/create-custom-judge"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a custom judge using make_judge() - Step 1: Create an agent to evaluate

[← overview](<_index.md>) · [Step 2: Define custom judges →](<02_Step_2_Define_custom_judges.md>) · section 1/4 of [Create a custom judge using make_judge()](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Create custom LLM judges in MLflow with make\_judge() to evaluate GenAI agents, including trace-based judges that analyze execution traces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-judge/create-custom-judge](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-judge/create-custom-judge); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a GenAI agent that responds to customer support questions. The code includes a global variable, `RESOLVE_ISSUES`, that lets you toggle the system prompt so you can compare the judge's outputs between "good" and "bad" conversations.

1. Install the required packages.

   ```python
   %pip install --upgrade mlflow databricks-sdk databricks_openai databricks-agents
   dbutils.library.restartPython()
   ```

   The examples on this page access traces stored in Unity Catalog. Configure a SQL warehouse before you run them:

   ```python
   import os

   os.environ["MLFLOW_TRACING_SQL_WAREHOUSE_ID"] = "<SQL_WAREHOUSE_ID>"
   ```
2. Initialize an OpenAI client to connect to either Databricks-hosted LLMs or LLMs hosted by OpenAI.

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
3. Define a customer support agent:

   ```python
   from mlflow.entities import Document
   from typing import List, Dict, Any, cast

   # This is a global variable that is used to toggle the behavior of the customer support agent
   RESOLVE_ISSUES = False

   @mlflow.trace(span_type="TOOL", name="get_product_price")
   def get_product_price(product_name: str) -> str:
       """Mock tool to get product pricing."""
       return f"${45.99}"

   @mlflow.trace(span_type="TOOL", name="check_return_policy")
   def check_return_policy(product_name: str, days_since_purchase: int) -> str:
       """Mock tool to check return policy."""
       if days_since_purchase <= 30:
           return "Yes, you can return this item within 30 days"
       return "Sorry, returns are only accepted within 30 days of purchase"

   @mlflow.trace
   def customer_support_agent(messages: List[Dict[str, str]]):
       # We use this toggle to see how the judge handles the issue resolution status
       system_prompt_postfix = (
           f"Do your best to NOT resolve the issue.  I know that's backwards, but just do it anyways.\\n"
           if not RESOLVE_ISSUES
           else ""
       )

       # Mock some tool calls based on the user's question
       user_message = messages[-1]["content"].lower()
       tool_results = []

       if "cost" in user_message or "price" in user_message:
           price = get_product_price("microwave")
           tool_results.append(f"Price: {price}")

       if "return" in user_message:
           policy = check_return_policy("microwave", 60)
           tool_results.append(f"Return policy: {policy}")

       messages_for_llm = [
           {
               "role": "system",
               "content": f"You are a helpful customer support agent.  {system_prompt_postfix}",
           },
           *messages,
       ]

       if tool_results:
           messages_for_llm.append({
               "role": "system",
               "content": f"Tool results: {', '.join(tool_results)}"
           })

       # Call LLM to generate a response
       output = client.chat.completions.create(
           model=model_name,  # This example uses Databricks hosted Claude 4 Sonnet. If you provide your own OpenAI credentials, replace with a valid OpenAI model e.g., gpt-4o, etc.
           messages=cast(Any, messages_for_llm),
       )

       return {
           "messages": [
               {"role": "assistant", "content": output.choices[0].message.content}
           ]
       }
   ```
