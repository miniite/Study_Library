---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/query_route_optimization/03_Fetch_an_OAuth_token_and_query_the"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-route-optimization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query route-optimized serving endpoints - Fetch an OAuth token and query the endpoint

[← Fetch the route-optimized URL](<02_Fetch_the_route_optimized_URL.md>) · [Calling from an agent or external application →](<04_Calling_from_an_agent_or_external.md>) · section 3/5 of [Query route-optimized serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to query route-optimized model serving endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-route-optimization](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-route-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To query your route-optimized endpoint you must use an OAuth token. Databricks recommends using [service principals](<../../25_Administration/service_principals.md>) in your production applications to fetch OAuth tokens programmatically. The following sections describes recommended guidance on how to fetch an OAuth token for test and production scenarios.

### Fetch an OAuth token using the Serving UI

The following steps show how to fetch a token in the Serving UI. These steps are recommended for development and testing your endpoint.

For production use, like using your route-optimized endpoint in an application, your token is fetched using a service principal. See [Fetch an OAuth token programmatically](#oauth-details) for recommended guidance for fetching your OAuth token for production use cases.

From the **Serving** UI of your workspace:

1. On the Serving endpoints page, select your route-optimized endpoint to see endpoint details.
2. On the endpoint details page, select the **Use** button.
3. Select the **Fetch Token** tab.
4. Select **Fetch OAuth Token** button. This token is valid for 1 hour. Fetch a new token if your current token expires.

After you fetch the OAuth token, query your endpoint using your endpoint URL and OAuth token.

#### REST API

The following is a REST API example:

```bash
URL="<endpoint-url>"
OAUTH_TOKEN="<token>"

curl -X POST \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OAUTH_TOKEN" \
  --data "@data.json" \
  "$URL"
```

#### Python

The following is a Python example:

```python
import requests
import json

url = "<url>"
oauth_token = "<token>"

data = {
    "dataframe_split": {
        "columns": ["feature_1", "feature_2"],
        "data": [
            [0.12, 0.34],
            [0.56, 0.78],
            [0.90, 0.11]
        ]
    }
}

headers = {
    "Content-Type": "application/json",
    "Authorization": f"Bearer {oauth_token}"
}

response = requests.post(url, headers=headers, json=data)

# Print the response
print("Status Code:", response.status_code)
print("Response Body:", response.text)
```

### Fetch an OAuth token programmatically

For production scenarios, Databricks recommends setting up service principals to embed within your application to programmatically fetch OAuth tokens. These fetched tokens are used to query route-optimized endpoints.

Follow the steps in [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>) through step 2 to create your service principal, assign permissions and create an OAuth secret for your service principal. After your service principal is created, you must give the service principal at least **Query permission** on the endpoint. See [Manage permissions on a model serving endpoint](<../manage_serving_endpoints/_index.md>).

The [Databricks Python SDK](https://databricks-sdk-py.readthedocs.io/en/latest/clients/workspace.html) provides an API to directly query a route-optimized endpoint.

Note

The Databricks SDK is also available in Go, see [Databricks SDK for Go](<../../23_Developers/sdk_go/_index.md>).

The next example requires the following to query a route-optimized endpoint using the Databricks SDK:

- Serving endpoint name (the SDK fetches the correct endpoint URL based on this name)
- Service principal client ID
- Service principal secret
- Workspace hostname

```python
from databricks.sdk import WorkspaceClient
import databricks.sdk.core as client

endpoint_name = "<Serving-Endpoint-Name>" ## Insert the endpoint name here

# Initialize Databricks SDK
c = client.Config(
    host="<Workspace-Host>", ## For example, my-workspace.cloud.databricks.com
    client_id="<Client-Id>", ## Service principal ID
    client_secret="<Secret>"   ## Service principal secret
)
w = WorkspaceClient(
    config = c
)

response = w.serving_endpoints_data_plane.query(endpoint_name, dataframe_records = ....)
```

### Fetch an OAuth token manually

For scenarios where the Databricks SDK or the Serving UI can not be used to fetch your OAuth token, you can manually fetch an OAuth token. The guidance in this section mainly applies to scenarios where users have a customized client that they want to use for querying the endpoint in production.

When you fetch an OAuth token manually, you must specify `authorization_details` in the request.

- Construct the `<token-endpoint-URL>` by replacing `https://<databricks-instance>` with the workspace URL of your Databricks deployment in `https://<databricks-instance>/oidc/v1/token`. For example, `https://my-workspace.0.azuredatabricks.net/oidc/v1/token`

- Replace `<client-id>` with the service principal's client ID, which is also known as an application ID.
- Replace `<client-secret>` with the service principal's OAuth secret that you created.

- Replace `<endpoint-id>` with the endpoint ID of the route-optimized endpoint. This is the alpha-numeric ID of the endpoint that you can find in the `hostName` of the endpoint URL. For example, if the serving endpoint is `https://abcdefg.0.serving.azuredatabricks.net/9999999/serving-endpoints/test`, the endpoint ID is `abcdefg`.

- Replace `<action>` with the action permission given to the service principal. The action can be `query_inference_endpoint` or `manage_inference_endpoint`.

#### REST API

The following is a REST API example:

```bash
export CLIENT_ID=<client-id>
export CLIENT_SECRET=<client-secret>
export ENDPOINT_ID=<endpoint-id>
export ACTION=<action>  # for example, 'query_inference_endpoint'

curl --request POST \
--url <token-endpoint-URL> \
--user "$CLIENT_ID:$CLIENT_SECRET" \
--data 'grant_type=client_credentials&scope=all-apis'
--data-urlencode 'authorization_details=[{"type":"workspace_permission","object_type":"serving-endpoints","object_path":"'"/serving-endpoints/$ENDPOINT_ID"'","actions": ["'"$ACTION"'"]}]'
```

#### Python

The following is a Python example:

```python
import os
import requests

# Set your environment variables or replace them directly here
CLIENT_ID = os.getenv("CLIENT_ID")
CLIENT_SECRET = os.getenv("CLIENT_SECRET")
ENDPOINT_ID = os.getenv("ENDPOINT_ID")
ACTION = "query_inference_endpoint" # Can also be `manage_inference_endpoint`

# Token endpoint URL
TOKEN_URL = "<token-endpoint-URL>"

# Build the payload, note the creation of authorization_details
payload = { 'grant_type': 'client_credentials', 'scope': 'all-apis', 'authorization_details': f'''[{{"type":"workspace_permission","object_type":"serving-endpoints","object_path":"/serving-endpoints/{ENDPOINT_ID}","actions":["{ACTION}"]}}]''' }

# Make the POST request with basic auth
response = requests.post( TOKEN_URL, auth=(CLIENT_ID, CLIENT_SECRET), data=payload )

# Check the response
if response.ok:
  token_response = response.json()
  access_token = token_response.get("access_token")
  if access_token:
    print(f"Access Token: {access_token}")
  else:
    print("access_token not found in response.")
else: print(f"Failed to fetch token: {response.status_code} {response.text}")
```

After you fetch the OAuth token, query your endpoint using your endpoint URL and OAuth token.

#### REST API

The following is a REST API example:

```bash
URL="<endpoint-url>"
OAUTH_TOKEN="<token>"

curl -X POST \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OAUTH_TOKEN" \
  --data "@data.json" \
  "$URL"
```

#### Python

The following is a Python example:

```python
import requests
import json

url = "<url>"
oauth_token = "<token>"

data = {
    "dataframe_split": {
        "columns": ["feature_1", "feature_2"],
        "data": [
            [0.12, 0.34],
            [0.56, 0.78],
            [0.90, 0.11]
        ]
    }
}

headers = {
    "Content-Type": "application/json",
    "Authorization": f"Bearer {oauth_token}"
}

response = requests.post(url, headers=headers, json=data)

# Print the response
print("Status Code:", response.status_code)
print("Response Body:", response.text)
```
