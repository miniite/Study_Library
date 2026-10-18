---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_app/02_Step_1_Create_your_application"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Evaluate and improve an agent - Step 1: Create your application

[← Prerequisites](<01_Prerequisites.md>) · [Step 2: Simulate production traffic →](<03_Step_2_Simulate_production_traffic.md>) · section 2/10 of [Tutorial: Evaluate and improve an agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Evaluate and improve an agent in MLflow using evaluation datasets and LLM judges to assess quality, detect regressions, and compare app versions with `mlflow.genai.evaluate()`.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The first step is to create the email generation app. The retrieval component is marked with [`span_type="RETRIEVER"`](<../overview.md>) to enable MLflow's retrieval-specific LLM judges.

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
2. Create the email generation app:

   ```python
   from mlflow.entities import Document
   from typing import List, Dict

   # Simulated customer relationship management database
   CRM_DATA = {
       "Acme Corp": {
           "contact_name": "Alice Chen",
           "recent_meeting": "Product demo on Monday, very interested in enterprise features. They asked about: advanced analytics, real-time dashboards, API integrations, custom reporting, multi-user support, SSO authentication, data export capabilities, and pricing for 500+ users",
           "support_tickets": ["Ticket #123: API latency issue (resolved last week)", "Ticket #124: Feature request for bulk import", "Ticket #125: Question about GDPR compliance"],
           "account_manager": "Sarah Johnson"
       },
       "TechStart": {
           "contact_name": "Bob Martinez",
           "recent_meeting": "Initial sales call last Thursday, requested pricing",
           "support_tickets": ["Ticket #456: Login issues (open - critical)", "Ticket #457: Performance degradation reported", "Ticket #458: Integration failing with their CRM"],
           "account_manager": "Mike Thompson"
       },
       "Global Retail": {
           "contact_name": "Carol Wang",
           "recent_meeting": "Quarterly review yesterday, happy with platform performance",
           "support_tickets": [],
           "account_manager": "Sarah Johnson"
       }
   }

   # Use a retriever span to enable MLflow's predefined RetrievalGroundedness judge to work
   @mlflow.trace(span_type="RETRIEVER")
   def retrieve_customer_info(customer_name: str) -> List[Document]:
       """Retrieve customer information from CRM database"""
       if customer_name in CRM_DATA:
           data = CRM_DATA[customer_name]
           return [
               Document(
                   id=f"{customer_name}_meeting",
                   page_content=f"Recent meeting: {data['recent_meeting']}",
                   metadata={"type": "meeting_notes"}
               ),
               Document(
                   id=f"{customer_name}_tickets",
                   page_content=f"Support tickets: {', '.join(data['support_tickets']) if data['support_tickets'] else 'No open tickets'}",
                   metadata={"type": "support_status"}
               ),
               Document(
                   id=f"{customer_name}_contact",
                   page_content=f"Contact: {data['contact_name']}, Account Manager: {data['account_manager']}",
                   metadata={"type": "contact_info"}
               )
           ]
       return []

   @mlflow.trace
   def generate_sales_email(customer_name: str, user_instructions: str) -> Dict[str, str]:
       """Generate personalized sales email based on customer data & a sale's rep's instructions."""
       # Retrieve customer information
       customer_docs = retrieve_customer_info(customer_name)

       # Combine retrieved context
       context = "\n".join([doc.page_content for doc in customer_docs])

       # Generate email using retrieved context
       prompt = f"""You are a sales representative. Based on the customer information below,
       write a brief follow-up email that addresses their request.

       Customer Information:
       {context}

       User instructions: {user_instructions}

       Keep the email concise and personalized."""

       response = client.chat.completions.create(
           model=model_name, # This example uses a Databricks hosted LLM - you can replace this with any AI Gateway or Model Serving endpoint. If you provide your own OpenAI credentials, replace with a valid OpenAI model e.g., gpt-4o, etc.
           messages=[
               {"role": "system", "content": "You are a helpful sales assistant."},
               {"role": "user", "content": prompt}
           ],
           max_tokens=2000
       )

       return {"email": response.choices[0].message.content}

   # Test the application
   result = generate_sales_email("Acme Corp", "Follow up after product demo")
   print(result["email"])
   ```


