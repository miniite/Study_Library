---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/unstructured_retrieval_tools/02_Query_a_vector_search_index_outsid"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect agents to unstructured data - Query a vector search index outside Databricks

[← Develop a retriever with AI Bridge (recommended)](<01_Develop_a_retriever_with_AI_Bridge.md>) · [Add tracing to a retriever tool →](<03_Add_tracing_to_a_retriever_tool.md>) · section 2/7 of [Connect agents to unstructured data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Use Custom Agents to create agent tools to query unstructured data sources, such as a document corpus, using AI Search indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your vector index is hosted outside Azure Databricks, you can create a Unity Catalog connection to connect to the external service and use the connection in your agent code. See [Connect to external HTTP services](<../../06_Data_guides/http/_index.md>).

The following example queries an Azure AI Search index through an HTTP connection. You need a connection with permission to query that index and `USE CONNECTION` on the connection. Install `requests`, `databricks-sdk`, and `mlflow` before running the Python example.

1. Create a Unity Catalog connection to Azure AI Search using [HTTP connection setup](<../../06_Data_guides/http/_index.md>). This example uses a bearer token; choose the authentication method your Azure AI Search deployment requires.

   ```sql
   CREATE CONNECTION azure_search_connection
   TYPE HTTP
   OPTIONS (
     host 'https://example.search.windows.net',
     base_path '/',
     bearer_token secret ('<secret-scope>','<secret-key>')
   );
   ```
2. Define the retriever tool in agent code using the Unity Catalog connection. This example uses MLflow decorators to enable agent tracing.

   Note

   To conform to the MLflow retriever schema, the retriever function should return a `List[Document]` object and use the `metadata` field in the Document class to add additional attributes to the returned document, such as `doc_uri` and `similarity_score`. See [MLflow Document](https://mlflow.org/docs/latest/python_api/mlflow.entities.html#mlflow.entities.Document).

   ```python
   import mlflow
   import requests
   from databricks.sdk import WorkspaceClient
   from mlflow.entities import Document

   class VectorSearchRetriever:
       def __init__(self, connection_name, index_name):
           self.workspace = WorkspaceClient()
           self.connection_name = connection_name
           self.index_name = index_name

       @mlflow.trace(span_type="RETRIEVER", name="vector_search")
       def __call__(self, query_vector: list[float], score_threshold: float = 0.0) -> list[Document]:
           response = requests.post(
               f"{self.workspace.config.host}/api/2.0/unity-catalog/connections/"
               f"{self.connection_name}/proxy/indexes/{self.index_name}/docs/search",
               params={"api-version": "2024-07-01"},
               headers=self.workspace.config.authenticate(),
               json={
                   "select": "HotelId,HotelName,Description,Category",
                   "vectorQueries": [{
                       "vector": query_vector,
                       "k": 7,
                       "fields": "DescriptionVector",
                       "kind": "vector",
                       "exhaustive": True,
                   }],
               },
               timeout=30,
           )
           response.raise_for_status()
           return self.parse_results(response.json(), score_threshold)

       @mlflow.trace(span_type="PARSER")
       def parse_results(self, results, score_threshold) -> list[Document]:
           return [
               Document(
                   page_content=item.get("Description", ""),
                   id=item.get("HotelId"),
                   metadata={
                       "similarity_score": item.get("@search.score", 0),
                       "HotelName": item.get("HotelName"),
                       "Category": item.get("Category"),
                   },
               )
               for item in results.get("value", [])
               if item.get("@search.score", 0) >= score_threshold
           ]
   ```
3. Generate a query embedding with the same model and dimensions used by your index. Save the numeric array as `query-vector.json`, then run the retriever:

   ```python
   import json
   from pathlib import Path

   query_vector = json.loads(Path("query-vector.json").read_text())
   retriever = VectorSearchRetriever("azure_search_connection", "hotels_vector_index")
   results = retriever(query_vector, score_threshold=0.1)
   for document in results:
       print(document.page_content)
   ```
