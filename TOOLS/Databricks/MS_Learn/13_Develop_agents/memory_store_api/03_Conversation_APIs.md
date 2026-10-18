---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/memory_store_api/03_Conversation_APIs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-store-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Memory API reference (legacy) - Conversation APIs

[← Memory entry APIs](<02_Memory_entry_APIs.md>) · [overview ↑](<_index.md>) · section 3/3 of [Memory API reference (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - REST API reference for managed agent memory stores and memory entries on Databricks, including endpoints, request fields, and response fields.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-store-api](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-store-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A conversation stores OpenAI-compatible conversation state — messages, tool calls, and other items — in a memory store under a single scope. With a conversation, an agent persists and reloads session state server-side. You create each conversation against a memory store (three-part name) and a `scope`, and conversation operations require the same privileges as the underlying memory store.

| Operation | Endpoint | Required privilege |
| --- | --- | --- |
| [Create](#create-conversation) | `POST /api/2.1/unity-catalog/conversations` | `WRITE MEMORY STORE` on the store |
| [Get](#get-conversation) | `GET /api/2.1/unity-catalog/conversations/{conversation_id}` | `READ MEMORY STORE` on the store |
| [Update](#update-conversation) | `POST /api/2.1/unity-catalog/conversations/{conversation_id}` | `WRITE MEMORY STORE` on the store |
| [Delete](#delete-conversation) | `DELETE /api/2.1/unity-catalog/conversations/{conversation_id}` | `WRITE MEMORY STORE` on the store |

### Create a conversation

Creates a conversation bound to a memory store and scope.

- **Endpoint**: `POST /api/2.1/unity-catalog/conversations`
- **Required privilege**: `WRITE MEMORY STORE` on the store

```bash
curl -X POST "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/conversations" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "memory_store": { "name": "main.default.support_agent_memory" },
    "scope": { "kind": "user", "value": "user-123" },
    "metadata": { "source": "support-chat" }
  }'
```

Request fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `memory_store` | `object` | Yes | Memory store backing the conversation. |
| `memory_store.name` | `string` | Yes | Three-part fully qualified name of the memory store: `catalog.schema.memory_store`. |
| `scope` | `object` | Yes | Scope the conversation is pinned to. |
| `scope.kind` | `string` | Yes | Scope kind, for example `user` or `user_defined`. |
| `scope.value` | `string` | Yes | Kind-specific scope value, for example an end-user ID. |
| `metadata` | `object` | No | Caller-controlled key-value metadata. Up to 16 keys; keys up to 64 characters, values up to 512 characters. |
| `items` | `array` | No | Initial OpenAI conversation items to seed the conversation (up to 20). Items without a `type` are stored as message items. |

### Get a conversation

Retrieves a conversation by its ID.

- **Endpoint**: `GET /api/2.1/unity-catalog/conversations/{conversation_id}`
- **Required privilege**: `READ MEMORY STORE` on the store

```bash
curl -X GET \
  "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/conversations/${CONVERSATION_ID}" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
```

### Update a conversation

Updates a conversation's `metadata`.

- **Endpoint**: `POST /api/2.1/unity-catalog/conversations/{conversation_id}`
- **Required privilege**: `WRITE MEMORY STORE` on the store

```bash
curl -X POST \
  "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/conversations/${CONVERSATION_ID}" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{ "metadata": { "source": "support-chat", "resolved": "true" } }'
```

### Delete a conversation

Deletes a conversation and its items.

- **Endpoint**: `DELETE /api/2.1/unity-catalog/conversations/{conversation_id}`
- **Required privilege**: `WRITE MEMORY STORE` on the store

```bash
curl -X DELETE \
  "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/conversations/${CONVERSATION_ID}" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
```

### Conversation response fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | `string` | Server-assigned conversation ID. |
| `object` | `string` | Always `conversation`. |
| `created_at` | `integer` | Creation time in Unix epoch seconds. |
| `metadata` | `object` | Caller-supplied key-value metadata. |

### Conversation item APIs

Items are the individual messages and tool calls within a conversation. They follow the OpenAI conversation items shape and use OpenAI-compatible pagination (`after`, `limit`, `has_more`).

| Operation | Endpoint | Required privilege |
| --- | --- | --- |
| Create items | `POST /api/2.1/unity-catalog/conversations/{conversation_id}/items` | `WRITE MEMORY STORE` on the store |
| Get item | `GET /api/2.1/unity-catalog/conversations/{conversation_id}/items/{item_id}` | `READ MEMORY STORE` on the store |
| List items | `GET /api/2.1/unity-catalog/conversations/{conversation_id}/items` | `READ MEMORY STORE` on the store |
| Delete item | `DELETE /api/2.1/unity-catalog/conversations/{conversation_id}/items/{item_id}` | `WRITE MEMORY STORE` on the store |
