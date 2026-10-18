---
id: "TOOLS/Databricks/MS_Learn/18_Compute/events_api_updates"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/events-api-updates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cluster events API pagination changes

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/events-api-updates)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the upcoming deprecation of pagination fields in the `cluster_events` API endpoint and how to migrate to the new token-based pagination.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/events-api-updates](https://learn.microsoft.com/en-us/azure/databricks/compute/events-api-updates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To improve API performance, Azure Databricks is updating how pagination works in the [Cluster events API](https://docs.databricks.com/api/workspace/clusters/events).

On November 30, 2026, Azure Databricks will deprecate the `limit`, `offset`, `total_count`, and `next_page` fields in the `/api/2.1/clusters/events` API endpoint. These fields will be replaced with new token-based pagination fields to improve API performance.

## What's changing

The cluster events API currently uses limit and offset-based pagination to retrieve batches of cluster events. This will be replaced with token-based pagination using the following new fields:

- `page_size` (replaces `limit`)
- `page_token` (replaces `offset`)
- `next_page_token` (replaces `next_page`)
- `prev_page_token` (new field for backward pagination)

The `total_count` field will also be removed from API responses.

## Action required

Before November 30, 2026, you must:

1. Update any code that uses the cluster events API to use the new pagination fields instead of the deprecated fields.
2. Update any third-party tooling or integrations that depend on the cluster events API to use the new pagination method.

## API request examples

The following examples show the deprecated pagination method and demonstrate how to use the new pagination method.

### Deprecated pagination method

The following example shows the deprecated pagination method that uses `limit` and `offset`:

```json
curl -X POST \
  https://<databricks-instance-url>/api/2.1/clusters/events \
  -H 'Authorization: Bearer <databricks-auth-token>' \
  -H 'Content-Type: application/json' \
  -d '{
        "cluster_id": "1234-567890-brick1",
        "start_time": 1617238800000,
        "end_time": 1619485200000,
        "event_types": ["STARTING", "TERMINATING"],
        "limit": 100,
        "offset": 0
      }'
```

The API response contained a `next_page` object that you would use to construct the next request.

### New pagination method

You can make the equivalent request using the new token-based pagination method using `page_size`:

```json
curl -X POST \
  https://<databricks-instance-url>/api/2.1/clusters/events \
  -H 'Authorization: Bearer <databricks-auth-token>' \
  -H 'Content-Type: application/json' \
  -d '{
        "cluster_id": "1234-567890-brick1",
        "start_time": 1617238800000,
        "end_time": 1619485200000,
        "event_types": ["STARTING", "TERMINATING"],
        "page_size": 100
      }'
```

The response contains a page of events along with a `next_page_token` that you can use to retrieve the next page of events:

```json
{
  "events": [
    {
      "cluster_id": "1234-567890-brick1",
      "timestamp": 1619471498409,
      "type": "TERMINATING",
      "details": {
        "reason": {
          "code": "INACTIVITY",
          "type": "SUCCESS",
          "parameters": {
            "inactivity_duration_min": "120"
          }
        }
      }
    },
    {
      "cluster_id": "1234-567890-brick1",
      "timestamp": 1619470210000,
      "type": "STARTING",
      "details": {
        "user": "someone@example.com"
      }
    }
  ],
  "next_page_token": "CAESFjEyMzQtNTY3ODkwLWJyaWNrMRgB",
  "prev_page_token": ""
}
```

You'll add the `next_page_token` value to the `page_token` field in the next request:

```json
curl -X POST \
  https://<databricks-instance-url>/api/2.1/clusters/events \
  -H 'Authorization: Bearer <databricks-auth-token>' \
  -H 'Content-Type: application/json' \
  -d '{
        "cluster_id": "1234-567890-brick1",
        "start_time": 1617238800000,
        "end_time": 1619485200000,
        "event_types": ["STARTING", "TERMINATING"],
        "page_size": 100,
        "page_token": "<next_page_token>"
      }'
```
