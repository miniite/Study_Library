---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/structured_retrieval_tools/04_Run_a_predefined_query_with_a_Unit"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect agents to structured data - Run a predefined query with a Unity Catalog function

[← Run SQL with the Databricks SQL MCP](<03_Run_SQL_with_the_Databricks_SQL_MC.md>) · [overview ↑](<_index.md>) · section 4/4 of [Connect agents to structured data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Connect Python agents to structured data with Genie One, a specific Genie Agent, Databricks SQL, or Unity Catalog functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/structured-retrieval-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a structured retrieval tool using Unity Catalog SQL functions when the query is known ahead of time and the agent provides the parameters.

The following example creates a Unity Catalog function called `lookup_customer_info`. It assumes you have a `customer_data` table with `customer_name`, `customer_id`, and `customer_email` columns.

Review the [function requirements and permissions](<../create_custom_tool/01_Requirements.md#requirements>). Replace `my_catalog.my_schema` with a catalog and schema where you can create functions, and adapt the table and column names to your data. Run the following code in a SQL editor:

```sql
CREATE FUNCTION my_catalog.my_schema.lookup_customer_info(
  customer_name_input STRING COMMENT 'Name of the customer whose info to look up'
)
RETURNS STRING
COMMENT 'Returns metadata about a particular customer, given the customer''s name, including the customer''s email and ID. The
customer ID can be used for other queries.'
RETURN SELECT CONCAT(
    'Customer ID: ', customer_id, ', ',
    'Customer Email: ', customer_email
  )
  FROM my_catalog.my_schema.customer_data
  WHERE customer_name = customer_name_input
  LIMIT 1;
```

Test the function with a customer name from your table:

```sql
SELECT my_catalog.my_schema.lookup_customer_info('Example Customer');
```

Then use [Unity Catalog AI](https://docs.unitycatalog.io/ai/quickstart/) to [add the function to your agent](<../create_custom_tool/_index.md>). That guide includes LangGraph, OpenAI, Anthropic, and LlamaIndex examples.

## Use Genie in a multi-agent system

To coordinate Genie Agents with other agents and tools, see [Supervisor Agent](<../multi_agent_supervisor/_index.md>). For existing Model Serving integrations, see [Use Genie in multi-agent systems](<../multi_agent_genie.md>).

## Query a Genie Agent using MCP

To connect to a specific Genie Agent over MCP, see the [Genie Agent MCP reference](<../../12_Unity_Gateway/genie_agent.md>) for its URL and requirements. To query a Genie Agent from Python without MCP, use the [AI Bridge tool examples](#genie-python).
