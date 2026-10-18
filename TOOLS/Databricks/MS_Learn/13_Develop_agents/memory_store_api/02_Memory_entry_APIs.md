---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/memory_store_api/02_Memory_entry_APIs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-store-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Memory API reference (legacy) - Memory entry APIs

[← Prerequisites + Memory store APIs](<01_Prerequisites_Memory_store_APIs.md>) · [Conversation APIs →](<03_Conversation_APIs.md>) · section 2/3 of [Memory API reference (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - REST API reference for managed agent memory stores and memory entries on Databricks, including endpoints, request fields, and response fields.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-store-api](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-store-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Memory entries are the individual pieces of content stored inside a memory store. Each entry is identified by a **scope** and a **path**: `scope` is a partition key the caller assigns (for example, an end-user ID), and `path` is a soft path within that scope that must start with `/memories/` (for example, `/memories/preferences.md`). `scope` is required on every memory entry request.

| Operation | Endpoint | Required privilege |
| --- | --- | --- |
| [Create](#create-memory-entry) | `POST /api/2.1/unity-catalog/memory-stores/{full_name}/entries` | `WRITE MEMORY STORE` on the store |
| [Get](#get-memory-entry) | `GET /api/2.1/unity-catalog/memory-stores/{full_name}/entries:get` | `READ MEMORY STORE` on the store |
| [List](#list-memory-entries) | `GET /api/2.1/unity-catalog/memory-stores/{full_name}/entries` | `READ MEMORY STORE` on the store |
| [Update](#update-memory-entry) | `PATCH /api/2.1/unity-catalog/memory-stores/{full_name}/entries` | `WRITE MEMORY STORE` on the store |
| [Delete](#delete-memory-entry) | `DELETE /api/2.1/unity-catalog/memory-stores/{full_name}/entries` | `WRITE MEMORY STORE` on the store |
| [Search](#search-memory-entries) | `POST /api/2.1/unity-catalog/memory-stores/{full_name}/entries:search` | `READ MEMORY STORE` on the store |

### Create a memory entry

Creates a new memory entry in a memory store.

- **Endpoint**: `POST /api/2.1/unity-catalog/memory-stores/{full_name}/entries?scope=<scope>`
- **Required privilege**: `WRITE MEMORY STORE` on the store

`scope` is a query parameter; the request body is the entry itself.

```bash
curl -X POST \
  "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/memory-stores/main.default.agent_memory/entries?scope=user-42" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "path": "/memories/preferences.md",
    "contents": "The user prefers responses in English and uses formal tone.",
    "description": "User language and tone preferences"
  }'
```

Request fields:

| Field | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `scope` | query | `string` | Yes | Partition the entry belongs to, assigned by the caller (for example, an end-user ID). |
| `path` | body | `string` | Yes | Soft path identifying the entry within the scope. Must start with `/memories/`. Immutable. |
| `contents` | body | `string` | No | Free-form memory text content. |
| `description` | body | `string` | No | One-line summary of the memory entry. Serves as an index hook in list responses. |

### Get a memory entry

Retrieves a single memory entry by `scope` and `path`.

- **Endpoint**: `GET /api/2.1/unity-catalog/memory-stores/{full_name}/entries:get`
- **Required privilege**: `READ MEMORY STORE` on the store

```bash
curl -X GET \
  "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/memory-stores/main.default.agent_memory/entries:get?scope=user-42&path=/memories/preferences.md" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
```

### List memory entries

Lists memory entries in a scope.

- **Endpoint**: `GET /api/2.1/unity-catalog/memory-stores/{full_name}/entries`
- **Required privilege**: `READ MEMORY STORE` on the store

```bash
curl -X GET \
  "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/memory-stores/main.default.agent_memory/entries?scope=user-42" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
```

Query parameters:

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `scope` | `string` | Yes | Scope (partition) to list entries from. |
| `path_prefix` | `string` | No | Return only entries whose path starts with this prefix. |
| `page_size` | `integer` | No | Maximum entries per page. The server caps the page size. |
| `page_token` | `string` | No | Pagination token from a previous response. |

List responses omit `contents` (metadata only) and include a `next_page_token` when more pages remain.

### Update a memory entry

Applies a single edit operation to an existing entry's `contents`, identified by `scope` and `path`. Provide exactly one of `str_replace`, `insert`, or `replace_all`. `description` is editable: set it to replace the entry's description, or omit it to leave the description unchanged.

- **Endpoint**: `PATCH /api/2.1/unity-catalog/memory-stores/{full_name}/entries`
- **Required privilege**: `WRITE MEMORY STORE` on the store

```bash
curl -X PATCH \
  "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/memory-stores/main.default.agent_memory/entries" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "scope": "user-42",
    "path": "/memories/preferences.md",
    "replace_all": { "contents": "The user prefers responses in Spanish and uses casual tone." }
  }'
```

**Edit operations** (set exactly one):

| Operation | Fields | Behavior |
| --- | --- | --- |
| `replace_all` | `contents` | Overwrite the entry's full contents. |
| `str_replace` | `old_str`, `new_str` | Replace the single occurrence of `old_str` with `new_str` (must match exactly once). |
| `insert` | `insert_line`, `insert_text` | Insert `insert_text`; `insert_line` 0 = top, omitted = append to the end. |

### Delete a memory entry

Deletes a memory entry, identified by `scope` and `path`.

- **Endpoint**: `DELETE /api/2.1/unity-catalog/memory-stores/{full_name}/entries`
- **Required privilege**: `WRITE MEMORY STORE` on the store

```bash
curl -X DELETE \
  "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/memory-stores/main.default.agent_memory/entries?scope=user-42&path=/memories/preferences.md" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
```

### Search memory entries

Searches memory entries by keyword across path, content, and description fields.

- **Endpoint**: `POST /api/2.1/unity-catalog/memory-stores/{full_name}/entries:search`
- **Required privilege**: `READ MEMORY STORE` on the store

```bash
curl -X POST \
  "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/memory-stores/main.default.agent_memory/entries:search" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "scope": "user-42",
    "query": "language preferences"
  }'
```

Request fields: `scope` (required), `query` (required), `path_prefix` (optional), `top_k` (optional; defaults to 10, max 50).

### Memory entry response fields

| Field | Type | Description |
| --- | --- | --- |
| `path` | `string` | Soft path of the entry within its scope. |
| `contents` | `string` | Memory text. Omitted in List responses. |
| `description` | `string` | One-line summary. |
| `scope` | `string` | Scope (partition) the entry belongs to. |
| `memory_store_name` | `string` | Three-part name of the parent memory store. |
| `has_contents` | `boolean` | Whether the entry has non-empty `contents` (useful in List). |
| `create_time` | `string` | Creation timestamp (RFC 3339). |
| `update_time` | `string` | Last update timestamp (RFC 3339). |
