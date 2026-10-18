---
id: "TOOLS/Databricks/MS_Learn/23_Developers/rest_api/03_Best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/rest-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks REST API - Best practices

[← Call a REST API](<02_Call_a_REST_API.md>) · [overview ↑](<_index.md>) · section 3/3 of [Azure Databricks REST API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn about the Databricks REST API, how to call it, and performance best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/rest-api](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/rest-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections describe some performance best practices as the data in your workspace grows.

### Paginate LIST API responses

LIST APIs return results in pages instead of a single large response. To retrieve a complete result set, request the first page, then use the token in the response to request each subsequent page until no token is returned.

To page through a complete result set:

- Set `max_results=0` in your request. This lets the server choose an appropriate page size, which is more efficient than requesting a fixed number of results per page.
- Read the `next_page_token` field from each response. To request the next page, pass its value in the `page_token` query parameter of your next request.
- Repeat until a response omits `next_page_token` or returns it as an empty value. That response is the last page.
- Don't include `page_token` in the first request. Add it only for follow-up requests.

The following example uses this pattern to retrieve every table in a schema from the [Unity Catalog Table, List endpoint](https://docs.databricks.com/api/workspace/tables/list). The same loop works for any LIST API. Only the endpoint and the name of the array field in the response change. For example, the [Grants endpoint](https://docs.databricks.com/api/uc-grants/v1/get-effective-permissions) returns results in a `privilege_assignments` array instead of `tables`.

```Python
import requests

base_url = "https://example.cloud.databricks.com"  # No trailing slash
bearer_token = "<your-personal-access-token>"
catalog_name = "main"
schema_name = "default"

def list_tables(base_url, bearer_token, catalog_name, schema_name):
    endpoint = f"{base_url}/api/2.1/unity-catalog/tables"
    headers = {"Authorization": f"Bearer {bearer_token}"}
    params = {
        "catalog_name": catalog_name,
        "schema_name": schema_name,
        "max_results": 0,  # Let the server choose the page size.
    }

    tables = []
    while True:
        response = requests.get(endpoint, headers=headers, params=params)
        response.raise_for_status()
        body = response.json()

        tables.extend(body.get("tables", []))

        # Stop when the response no longer includes a page token.
        page_token = body.get("next_page_token")
        if not page_token:
            break
        params["page_token"] = page_token

    return tables
```

### Handle 429 rate-limit responses

Databricks enforces rate limits on REST API calls to keep workspaces responsive under heavy load. Limits are applied per endpoint and per workspace to support fair usage and availability. A request that exceeds the rate limit returns an HTTP `429 Too Many Requests` response.

Handle `429` responses gracefully by retrying with exponential backoff and jitter:

- **Exponential backoff**: After a `429`, wait before retrying, and double the wait time after each subsequent `429`. Set a maximum wait time and a maximum number of retries so that a request doesn't retry indefinitely.
- **Jitter**: Add a small random amount of time to each wait. Jitter spreads out retries from multiple clients so that they don't all retry at the same moment and cause repeated bursts of traffic.
- If a response includes a `Retry-After` header, wait at least that long before retrying.

Most HTTP client libraries can apply this retry behavior for you. For background on the algorithm, see [Exponential backoff and jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/).

For the rate limits that apply to specific APIs, see the API rate limits in [API rate limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits#limits-API-rate-limits).

### Trim response fields for performance

Some LIST APIs return fields that are expensive to compute or that make responses large. When you don't need these fields, use the request parameters that omit them to reduce response size and improve latency.

For example, the [Unity Catalog Tables API](https://docs.databricks.com/api/workspace/tables/list) supports the following parameters:

- `omit_properties=true`: Omits the `properties` field from each table in the response.
- `omit_columns=true`: Omits the `columns` field from each table in the response.

If you're listing tables only to retrieve their names, setting both parameters returns a smaller response and lists tables faster. Check the [REST API reference](https://docs.databricks.com/api/workspace/introduction) for the field-trimming parameters that each endpoint supports.

## Additional resources

- [Databricks SDKs](<../sdks.md>)
- [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/)
- [API rate limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits#limits-API-rate-limits)
- [REST API reference](https://docs.databricks.com/api/workspace/introduction)
