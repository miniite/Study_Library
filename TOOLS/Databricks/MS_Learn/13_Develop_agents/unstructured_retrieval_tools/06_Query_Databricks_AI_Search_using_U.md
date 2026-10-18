---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/unstructured_retrieval_tools/06_Query_Databricks_AI_Search_using_U"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect agents to unstructured data - Query Databricks AI Search using UC functions (deprecated)

[← Query an AI Search index using MCP (legacy)](<05_Query_an_AI_Search_index_using_MCP.md>) · [Custom retriever schemas (legacy) →](<07_Custom_retriever_schemas_legacy.md>) · section 6/7 of [Connect agents to unstructured data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Use Custom Agents to create agent tools to query unstructured data sources, such as a document corpus, using AI Search indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

For new Python agents, use [AI Bridge](#ai-bridge). The following example is a reference for existing integrations.

You can create a Unity Catalog function that wraps an [AI Search index](<../query_ai_search/_index.md>) query. This approach:

- Supports production use cases with governance and discoverability
- Uses the [vector\_search()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/vector_search) SQL function under the hood
- Supports automatic MLflow tracing
  - You must align the function's output to the [MLflow retriever schema](https://mlflow.org/docs/latest/genai/concepts/span/#retriever-spans) by using the `page_content` and `metadata` aliases.
  - Any additional metadata columns must be added to the `metadata` column using the [SQL map function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/map), rather than as top-level output keys.

Run the following code in a notebook or SQL editor to create the function:

```sql
CREATE OR REPLACE FUNCTION main.default.databricks_docs_vector_search (
  -- The agent uses this comment to determine how to generate the query string parameter.
  query STRING
  COMMENT 'The query string for searching Databricks documentation.'
) RETURNS TABLE
-- The agent uses this comment to determine when to call this tool. It describes the types of documents and information contained within the index.
COMMENT 'Executes a search on Databricks documentation to retrieve text documents most relevant to the input query.' RETURN
SELECT
  chunked_text as page_content,
  map('doc_uri', url, 'chunk_id', chunk_id) as metadata
FROM
  vector_search(
    -- Specify your AI Search index name here
    index => 'catalog.schema.databricks_docs_index',
    query => query,
    num_results => 5
  )
```

Follow the [function tool setup](<../create_custom_tool/01_Requirements.md#requirements>), then wrap this retriever with `UCFunctionToolkit` to use it in your agent. This enables automatic tracing through MLflow by automatically generating `RETRIEVER` span types in MLflow logs.

```python
from databricks_langchain import UCFunctionToolkit
from unitycatalog.ai.core.databricks import DatabricksFunctionClient

toolkit = UCFunctionToolkit(
    function_names=[
        "main.default.databricks_docs_vector_search"
    ],
    client=DatabricksFunctionClient(),
)
tools = toolkit.tools
```

Unity Catalog retriever tools have the following caveats:

- SQL clients might limit the maximum number of rows or bytes returned. To prevent data truncation, truncate column values returned by the UDF. For example, you could use `substring(chunked_text, 0, 8192)` to reduce the size of large content columns and avoid row truncation during execution.
- Because this tool is a wrapper for the `vector_search()` function, it is subject to the same limitations as the `vector_search()` function. See [Limitations](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/vector_search#limitations).

For more information about `UCFunctionToolkit` see [Unity Catalog documentation](https://docs.unitycatalog.io/ai/quickstart/).
