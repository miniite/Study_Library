---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_ai_search/05_Update_an_AI_Search_index"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create AI Search endpoints and indexes - Update an AI Search index

[← Create an AI Search index](<04_Create_an_AI_Search_index.md>) · [overview ↑](<_index.md>) · section 5/5 of [Create AI Search endpoints and indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Create Databricks AI Search endpoints and indexes using the UI, Python SDK, or REST API, and configure an endpoint to serve the embedding model of your choice.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Update a Delta Sync Index

Indexes created with **Continuous** sync mode automatically update when the source table or view changes. If you are using **Triggered** sync mode, you can start the sync using the UI, the Python SDK, or the REST API.

#### Databricks UI

1. In Catalog Explorer, navigate to the AI Search index.
2. On the **Overview** tab, in the **Data Ingest** section, click **Sync now**.

   ![Sync now button to sync an AI Search index from Catalog Explorer.](<../../_media/sync_now_bdffc2_c57bf1.png>).

#### Python SDK

For details, see the [Python SDK reference](https://api-docs.databricks.com/python/ai-search/databricks.ai_search.html).

```python
client = AISearchClient()
index = client.get_index(index_name="vector_search_demo.vector_search.en_wiki_index")

index.sync()
```

#### REST API

See the REST API reference documentation: [POST /api/2.0/vector-search/indexes/{index\_name}/sync](https://docs.databricks.com/api/workspace/vectorsearchindexes/syncindex).

### Update a Direct Vector Access Index

You can use the Python SDK or the REST API to insert, update, or delete data from a Direct Vector Access Index.

#### Python SDK

For details, see the [Python SDK reference](https://api-docs.databricks.com/python/ai-search/databricks.ai_search.html).

```python
index.upsert([
    {
        "id": 1,
        "field2": "value2",
        "field3": 3.0,
        "text_vector": [1.0] * 1024
    },
    {
        "id": 2,
        "field2": "value2",
        "field3": 3.0,
        "text_vector": [1.1] * 1024
    }
])
```

#### REST API

See the REST API reference documentation: [POST /api/2.0/vector-search/indexes](https://docs.databricks.com/api/workspace/vectorsearchindexes).

For production applications, Databricks recommends using service principals instead of personal access tokens. Performance can be improved by up to 100 msec per query.

The following code example illustrates how to update an index using a service principal.

```sh
export SP_CLIENT_ID=...
export SP_CLIENT_SECRET=...
export INDEX_NAME=...
export WORKSPACE_URL=https://...
export WORKSPACE_ID=...

# Set authorization details to generate OAuth token
export AUTHORIZATION_DETAILS='{"type":"unity_catalog_permission","securable_type":"table","securable_object_name":"'"$INDEX_NAME"'","operation": "WriteVectorIndex"}'

# Generate OAuth token
export TOKEN=$(curl -X POST --url $WORKSPACE_URL/oidc/v1/token -u "$SP_CLIENT_ID:$SP_CLIENT_SECRET" --data 'grant_type=client_credentials' --data 'scope=all-apis' --data-urlencode 'authorization_details=['"$AUTHORIZATION_DETAILS"']' | jq .access_token | tr -d '"')

# Get index URL
export INDEX_URL=$(curl -X GET -H 'Content-Type: application/json' -H "Authorization: Bearer $TOKEN" --url $WORKSPACE_URL/api/2.0/vector-search/indexes/$INDEX_NAME | jq -r '.status.index_url' | tr -d '"')

# Upsert data into AI Search index.
curl -X POST -H 'Content-Type: application/json' -H "Authorization: Bearer $TOKEN" --url https://$INDEX_URL/upsert-data --data '{"inputs_json": "[...]"}'

# Delete data from AI Search index
curl -X DELETE -H 'Content-Type: application/json' -H "Authorization: Bearer $TOKEN" --url https://$INDEX_URL/delete-data --data '{"primary_keys": [...]}'
```

The following code example illustrates how to update an index using a personal access token (PAT).

```sh
export TOKEN=...
export INDEX_NAME=...
export WORKSPACE_URL=https://...

# Upsert data into AI Search index.
curl -X POST -H 'Content-Type: application/json' -H "Authorization: Bearer $TOKEN" --url $WORKSPACE_URL/api/2.0/vector-search/indexes/$INDEX_NAME/upsert-data --data '{"inputs_json": "..."}'

# Delete data from AI Search index
curl -X DELETE -H 'Content-Type: application/json' -H "Authorization: Bearer $TOKEN" --url $WORKSPACE_URL/api/2.0/vector-search/indexes/$INDEX_NAME/delete-data --data '{"primary_keys": [...]}'
```

### How to make schema changes with no downtime

Schema changes to the source table are not supported unless you rebuild the index. This includes modifying existing columns and adding new columns. The index schema is fixed at creation time, so any schema changes require creating a new index to take effect.

Follow these steps to rebuild and deploy the index with no downtime:

1. Perform the schema change on your source table.
2. Create a new index using the updated schema.
3. After the new index is ready, switch traffic to the new index.
4. Delete the original index.
