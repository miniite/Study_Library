---
id: "TOOLS/Databricks/MS_Learn/23_Developers/rest_api/02_Call_a_REST_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/rest-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks REST API - Call a REST API

[← Workspace vs Account REST APIs](<01_Workspace_vs_Account_REST_APIs.md>) · [Best practices →](<03_Best_practices.md>) · section 2/3 of [Azure Databricks REST API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about the Databricks REST API, how to call it, and performance best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/rest-api](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/rest-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Databricks REST API call includes the following components:

- Depending on whether it is a workspace or account endpoint, either:
  - Your Databricks [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>)
  - Your Databricks [account console login URL](<../../25_Administration/account_settings.md#account-id>) and [account ID](<../../25_Administration/account_settings.md#account-id>)
- The REST API operation type, such as `GET`, `POST`, `PATCH`, or `DELETE`.
- The REST API operation path, such as `/api/2.0/clusters/get`.
- [Databricks authentication](https://docs.databricks.com/api/workspace/#authentication) information, such as a Databricks OAuth token.
- Any request payload or request query parameters that are supported by the REST API operation, such as a cluster's ID.

For information about how to structure a REST API request and how to parse response payloads for your preferred developer tool, see your provider's documentation.

### Example 1: Get clusters

The following example calls the [Cluster, List endpoint](https://docs.databricks.com/api/clusters/v2/list-clusters) to return a list of available clusters. It assumes that the `DATABRICKS_HOST` environment variable is set to your Databricks workspace URL and `DATABRICKS_TOKEN` is set to a Databricks token.

```bash
curl -X GET "$DATABRICKS_HOST/api/2.0/clusters/list" \
  -H "Authorization: Bearer $DATABRICKS_TOKEN"
```

```Python
import requests
import os

headers = {"Authorization": f"Bearer {os.getenv('DATABRICKS_TOKEN')}"}
response = requests.get(f"{os.getenv('DATABRICKS_HOST')}/api/2.0/clusters/list", headers=headers)

print(response.json())
```

### Example 2: Run a job

The following example calls the [Job, Run Now endpoint](https://docs.databricks.com/api/jobs/v2/run-now) to trigger a dry run of an existing job. It assumes that the `DATABRICKS_HOST` environment variable is set to your Databricks workspace URL and `DATABRICKS_TOKEN` is set to a Databricks token.

```bash
curl -X POST "$DATABRICKS_HOST/api/2.1/jobs/run-now" \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "job_id": 45678,
    "notebook_params": {
      "dry_run": "true",
      "start_date": "2026-08-27"
    }
  }'
```

```Python
import requests
import os

url = f"{os.getenv('DATABRICKS_HOST')}/api/2.1/jobs/run-now"
headers = {
    "Authorization": f"Bearer {os.getenv('DATABRICKS_TOKEN')}",
    "Content-Type": "application/json"
}
payload = {
    "job_id": 45678,
    "notebook_params": {"dry_run": "true", "start_date": "2026-08-27"}
}

response = requests.post(url, headers=headers, json=payload)
print(f"Run ID: {response.json().get('run_id')}")
```

### Example 3: Return account users

The following example calls the [Account User, List endpoint](https://docs.databricks.com/api/iam/v2/list-users) to return users in the Databricks account identified by `<account_id>`:

```bash
curl -X GET '<databricks-account-login-url>/api/2.0/identity/accounts/<account_id>/users' \
  --header "Authorization: Bearer $OAUTH_TOKEN"
```

```Python
import requests
import os

url = "<databricks-account-login-url>/api/2.0/identity/accounts/<account_id>/users"
headers = {"Authorization": f"Bearer {os.getenv('OAUTH_TOKEN')}"}

response = requests.get(url, headers=headers)
print(response.json())
```
