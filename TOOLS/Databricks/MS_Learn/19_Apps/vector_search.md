---
id: "TOOLS/Databricks/MS_Learn/19_Apps/vector_search"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/vector-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add an AI Search index resource to a Databricks app

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/vector-search)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to add AI Search indexes as Databricks Apps resources for semantic search and retrieval-augmented generation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/vector-search](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/vector-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add [AI Search indexes](<../13_Develop_agents/ai_search/_index.md>) as Databricks Apps resources to enable semantic search and similarity-based retrieval in your applications. AI Search indexes store and query high-dimensional vector embeddings, powering use cases like retrieval-augmented generation (RAG), semantic search, and recommendation systems.

Databricks AI Search was formerly known as Databricks Vector Search.

## Privilege requirements

To access an AI Search index, the app's service principal must have the `USE CATALOG` privilege on the parent catalog, the `USE SCHEMA` privilege on the parent schema, and the `SELECT` privilege on the index. When you add the index resource, Azure Databricks automatically grants these privileges to the app's service principal.

For this automatic granting to succeed, one of the following must be true for each privilege:

- **For `USE CATALOG`:** Either all account users have the `USE CATALOG` privilege on the catalog, or you have the `MANAGE` privilege on the catalog.
- **For `USE SCHEMA`:** Either all account users have the `USE SCHEMA` privilege on the schema, or you have the `MANAGE` privilege on the schema.
- **For `SELECT`:** Either all account users have the `SELECT` privilege on the index, or you have the `MANAGE` privilege on the index.

For more information about querying AI Search indexes with these permissions, see [How to query an AI Search index](<../13_Develop_agents/query_ai_search/_index.md>).

See [Unity Catalog privileges reference](<../27_Unity_Catalog/privileges_reference/_index.md>).

## Add an AI Search index resource

Before you add an AI Search index as a resource, review the [app resource prerequisites](<resources.md#resources-prereqs>).

1. In the **App resources** section when you create or edit an app, click **+ Add resource** > **Vector search index**.
2. Choose an AI Search index from the available indexes in your workspace. The index must already exist in Unity Catalog.
3. Select the permission level for your app:
   - **Can select:** Grants the app permission to query the AI Search index for similarity searches. Corresponds to the SELECT privilege.
4. (Optional) Specify a custom resource key, which is how you reference the index in your app configuration. The default key is `vector-search-index`.

Note

AI Search indexes are Unity Catalog tables with type `TABLE_ONLINE_VECTOR_INDEX_REPLICA` or `TABLE_ONLINE_VECTOR_INDEX_DIRECT`. When you select an AI Search index, you're selecting a specially configured table that supports semantic search operations.

## Environment variables

When you deploy an app with an AI Search index resource, Azure Databricks exposes the full three-level name through environment variables that you can reference using the `valueFrom` field.

**Example configuration:**

```yaml
env:
  - name: VECTOR_SEARCH_INDEX
    valueFrom: vector-search-index # Use your custom resource key if different
```

**Using the index in your application:**

```python
import os
from databricks.sdk import WorkspaceClient

# Access the AI Search index name
index_name = os.getenv("VECTOR_SEARCH_INDEX")

# Initialize workspace client
w = WorkspaceClient()

# Query the AI Search index
results = w.vector_search_indexes.query_index(
    index_name=index_name,
    query_text="What is machine learning?",
    num_results=10
)

# Process results
for result in results.manifest.columns:
    print(f"Result: {result}")
```

For more information, see [Use environment variables to access resources](<environment_variables.md#access-resources>).

## Remove an AI Search index resource

When you remove an AI Search index resource from an app, the app's service principal loses access to the index. The index itself remains unchanged and continues to be available for other users and applications that have appropriate permissions.

## Best practices

Consider the following when you work with AI Search index resources:

- Make sure the app's service principal has access to underlying data sources if the index references other tables.
- Monitor query performance and adjust index configuration or embedding models if response times degrade.
- Consider index refresh schedules to keep embeddings synchronized with source data.
- Use appropriate similarity metrics (cosine, euclidean, dot product) based on your embedding model.
