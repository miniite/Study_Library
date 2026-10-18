---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pat/04_Use_the_Azure_Databricks_REST_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with Azure Databricks personal access tokens (legacy) - Use the Azure Databricks REST API to issue personal access tokens

[← Perform personal access token authentication](<03_Perform_personal_access_token_auth.md>) · [overview ↑](<_index.md>) · section 4/4 of [Authenticate with Azure Databricks personal access tokens (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to set up Azure Databricks authentication by using Azure Databricks personal access tokens (PATs).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides a REST endpoint `/api/2.0/token/create` to issue PATs. See [Create a user token](https://docs.databricks.com/api/workspace/tokens/create) for API details.

In the following example, set these values:

- `<databricks-instance>`: Your Databricks workspace URL. For example, `dbc-abcd1234-5678.cloud.databricks.com`.
- `<your-existing-access-token>`: An existing valid PAT (string) that has permissions to create new tokens.
- `<lifetime-seconds>`: The token's lifetime in seconds.
- `<scopes>`: A list of scopes to assign to the token, or an empty array (`[]`) to grant full workspace access (the `all-apis` scope). See [Scoped personal access tokens](#scoped-pat).

```bash
curl -X POST https://<databricks-instance>/api/2.0/token/create \
-H "Authorization: Bearer <your-existing-access-token>" \
-H "Content-Type: application/json" \
-d '{
  "lifetime_seconds": <lifetime-seconds>,
  "scopes": [
    "sql",
    "authentication"
  ],
  "autoscope_enabled": true
}'
```

If successful, this results in a response payload similar to:

```json
{
  "token_value": "<your-newly-issued-pat>",
  "token_info": {
    "token_id": "<token-id>",
    "creation_time": <creation-timestamp>,
    "expiry_time": <expiry-timestamp>,
    "comment": "<comment>",
    "scopes": ["authentication", "sql"],
    "last_accessed_time": 0
  }
}
```

Provide the new token from the response in the Authorization header of subsequent calls to Databricks REST APIs. For example:

```bash
# This example uses a simple GET. For POST or other REST verbs, you may need to provide additional parameters.
curl -X GET "https://<databricks-instance>/api/2.0/<path-to-endpoint>" \
     -H "Authorization: Bearer <your-new-pat>"
```

```python
import requests

headers = {
    'Authorization': 'Bearer <your-new-pat>'
}
# This example is for an HTTP GET operation.
response = requests.get('https://<databricks-instance>/api/2.0/<path-to-endpoint>', headers=headers)
```

### Update the scopes of a personal access token

If a scoped token is missing the required scope for an API call, the request fails with an error indicating the missing scope. To update a token's scopes, use the REST endpoint `/api/2.0/token/<token_id>`. The calling token must have the `authentication` scope, which permits managing other tokens. Use the `update_mask` field to specify which token fields to update.

```bash
curl -X PATCH https://<databricks-instance>/api/2.0/token/<token_id> \
-H "Authorization: Bearer <your-existing-access-token>" \
-H "Content-Type: application/json" \
-d '{
  "token": {
    "scopes": ["sql", "unity-catalog"]
  },
  "update_mask": "scopes"
}'
```

To grant a token full workspace access (the `all-apis` scope), set `scopes` to an empty array (`"scopes": []`). The literal string `all-apis` is not an accepted scope value.

Note

Azure Databricks recommends assigning specific scopes instead of granting `all-apis` access. See [Auto-scoping for personal access tokens](#autoscoping).

Scope changes can take up to ten minutes to propagate.

To view all available scopes, use `GET /api/2.0/token-scopes`.
