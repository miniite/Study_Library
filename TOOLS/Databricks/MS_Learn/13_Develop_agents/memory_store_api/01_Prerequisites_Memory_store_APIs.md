---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/memory_store_api/01_Prerequisites_Memory_store_APIs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-store-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Memory API reference (legacy) - Prerequisites + Memory store APIs

[← overview](<_index.md>) · [Memory entry APIs →](<02_Memory_entry_APIs.md>) · section 1/3 of [Memory API reference (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - REST API reference for managed agent memory stores and memory entries on Databricks, including endpoints, request fields, and response fields.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-store-api](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-store-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

Generate an OAuth token using the Databricks CLI to call the APIs:

```bash
databricks auth login --host ${DATABRICKS_HOST}
databricks auth token
```

A memory store is a Unity Catalog securable that acts as a container for memory entries. Memory stores use three-level naming: `catalog.schema.memory_store_name`.

| Operation | Endpoint | Required privilege |
| --- | --- | --- |
| [Create](#create-memory-store) | `POST /api/2.1/unity-catalog/memory-stores` | `CREATE MEMORY STORE` on the parent schema |
| [Get](#get-memory-store) | `GET /api/2.1/unity-catalog/memory-stores/{full_name}` | `READ MEMORY STORE` on the store |
| [List](#list-memory-stores) | `GET /api/2.1/unity-catalog/memory-stores` | `USE SCHEMA` on the parent schema |
| [Update](#update-memory-store) | `PATCH /api/2.1/unity-catalog/memory-stores/{full_name}` | `MANAGE` on the store |
| [Delete](#delete-memory-store) | `DELETE /api/2.1/unity-catalog/memory-stores/{full_name}` | `MANAGE` on the store |

### Create a memory store

Creates a new memory store under a parent schema.

- **Endpoint**: `POST /api/2.1/unity-catalog/memory-stores`
- **Required privilege**: `CREATE MEMORY STORE` on the parent schema

```bash
curl -X POST "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/memory-stores" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "agent_memory",
    "catalog_name": "main",
    "schema_name": "default",
    "description": "Memory store for customer support agents"
  }'
```

Request fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `string` | Yes | Short name for the memory store. Must match `[A-Za-z0-9_-]+`, 1-255 characters. Unique within the parent schema. |
| `catalog_name` | `string` | Yes | Name of the parent catalog. |
| `schema_name` | `string` | Yes | Name of the parent schema, relative to the catalog. |
| `description` | `string` | No | Human-readable description of the memory store. |

### Get a memory store

Retrieves a memory store by its three-part fully qualified name.

- **Endpoint**: `GET /api/2.1/unity-catalog/memory-stores/{full_name}`
- **Required privilege**: `READ MEMORY STORE` on the store

```bash
curl -X GET \
  "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/memory-stores/main.default.agent_memory" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
```

### List memory stores

Lists memory stores in a schema. Results are filtered to stores the caller can read.

- **Endpoint**: `GET /api/2.1/unity-catalog/memory-stores`
- **Required privilege**: `USE SCHEMA` on the parent schema

```bash
curl -X GET \
  "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/memory-stores?catalog_name=main&schema_name=default" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
```

Query parameters:

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `catalog_name` | `string` | Yes | Parent catalog name. |
| `schema_name` | `string` | Yes | Parent schema name. |
| `page_token` | `string` | No | Pagination token from a previous response. |
| `max_results` | `integer` | No | Maximum stores per page. Defaults to 100, max 1000. |

### Update a memory store

Updates mutable fields on a memory store. Currently only `description` is mutable.

- **Endpoint**: `PATCH /api/2.1/unity-catalog/memory-stores/{full_name}`
- **Required privilege**: `MANAGE` on the store

```bash
curl -X PATCH \
  "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/memory-stores/main.default.agent_memory" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "memory_store": {
      "description": "Updated description for the memory store"
    },
    "update_mask": "description"
  }'
```

### Delete a memory store

Deletes a memory store and all of its memory entries.

- **Endpoint**: `DELETE /api/2.1/unity-catalog/memory-stores/{full_name}`
- **Required privilege**: `MANAGE` on the store

```bash
curl -X DELETE \
  "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/memory-stores/main.default.agent_memory" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
```

### Memory store response fields

| Field | Type | Description |
| --- | --- | --- |
| `name` | `string` | Short name of the memory store. |
| `catalog_name` | `string` | Parent catalog name. |
| `schema_name` | `string` | Parent schema name. |
| `description` | `string` | Human-readable description. |
| `owner` | `string` | UC principal that owns the store. Set on create. |
| `full_name` | `string` | Three-part fully qualified name: `catalog.schema.name`. |
| `memory_store_id` | `string` | Server-assigned UUID. |
| `securable_type` | `string` | Always `MEMORY_STORE`. |
| `created_at` | `integer` | Creation time in Unix epoch milliseconds. |
| `updated_at` | `integer` | Last update time in Unix epoch milliseconds. |
| `created_by` | `string` | Principal that created the store. |
