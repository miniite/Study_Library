---
id: "TOOLS/Databricks/MS_Learn/19_Apps/connect_local/01_Requirements_Authentication_method"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connect-local"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to an API Databricks app using token authentication - Requirements + Authentication methods

[← overview](<_index.md>) · [Specify OAuth scopes for user authorization →](<02_Specify_OAuth_scopes_for_user_auth.md>) · section 1/4 of [Connect to an API Databricks app using token authentication](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to connect to your Azure Databricks app APIs using token-based authentication from local machines, external applications, and other apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connect-local](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connect-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

To connect to a Databricks app using token authentication, you must meet the following requirements:

- The app must expose at least one API endpoint accessible using `/api/` routes.
- You must have `CAN USE` permission on the app. See [Configure permissions for a Databricks app](<../permissions.md>).
- You must be able to generate a Azure Databricks access token using one of the supported authentication methods.

Note

You can't call a Databricks app directly using an Azure Entra ID token. Token federation requires a client-side token exchange step, which Azure Databricks doesn't perform server-side. To use Azure Entra ID tokens for authentication, you must first exchange them for OAuth tokens. See [Authenticate with an identity provider token](<../../23_Developers/oauth_federation_exchange/_index.md>).

Choose the authentication method that matches your connection scenario:

### Local development

For connecting from your local development environment, use the Databricks CLI or SDKs with your user credentials.

1. Log in with the CLI:

   ```bash
   databricks auth login --host https://<workspace-url> --profile my-env
   ```

   Azure Databricks recommends using [OAuth user-to-machine (U2M) authentication](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication#u2m-auth).
2. Generate an access token:

   #### CLI

   ```bash
   databricks auth token --profile my-env
   ```

   #### Python

   ```python
   from databricks.sdk.core import Config
   config = Config(profile="my-env")
   token = config.oauth_token().access_token
   ```

### External applications

For programmatic access from external applications, use service principal authentication with machine-to-machine (M2M) credentials. See [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>).

1. Create a service principal and obtain the client ID and secret. See [Service principals](<../../25_Administration/service_principals.md>).
2. Generate an access token using the Databricks SDK:

   ```python
   from databricks.sdk import WorkspaceClient
   import requests

   # Option 1: Explicit credentials
   wc = WorkspaceClient(
       host="https://<workspace-url>",
       client_id="<service-principal-client-id>",
       client_secret="<service-principal-client-secret>"
   )

   # Option 2: Environment variables
   # Set DATABRICKS_HOST, DATABRICKS_CLIENT_ID, DATABRICKS_CLIENT_SECRET
   wc = WorkspaceClient()

   # Generate Bearer token
   headers = wc.config.authenticate()
   ```

### From other Databricks apps

When you connect from one Databricks app to another, the app handles authentication automatically using its assigned service principal.

```python
from databricks.sdk import WorkspaceClient
import requests

# No explicit credentials needed, uses app's service principal
wc = WorkspaceClient()
headers = wc.config.authenticate()
```

### From an Azure Databricks notebook

To call an app API from an Azure Databricks notebook, you must exchange the notebook's internal token for an audience-scoped OAuth token, then use that token to query the app.

1. Get the app's OAuth client ID. Retrieve the ID using the Azure Databricks SDK:

   ```python
   from databricks.sdk import WorkspaceClient

   w = WorkspaceClient()
   app_client_id = w.apps.get("<app-name>").oauth2_app_client_id
   ```
2. Exchange the notebook token for an audience-scoped access token:

   ```python
   import requests

   url = "https://<workspace-url>/oidc/v1/token"
   notebook_token = (
       dbutils.notebook.entry_point.getDbutils()
       .notebook().getContext().apiToken().get()
   )

   data = {
       "grant_type": "urn:ietf:params:oauth:grant-type:token-exchange",
       "subject_token": notebook_token,
       "subject_token_type": "urn:databricks:params:oauth:token-type:personal-access-token",
       "requested_token_type": "urn:ietf:params:oauth:token-type:access_token",
       "scope": "all-apis",
       "audience": app_client_id,
   }

   response = requests.post(url=url, data=data)
   audience_token = response.json()["access_token"]
   ```
3. Use the `audience_token` as the Bearer token to call your app. For examples, see [Send requests to the app](#send-requests-to-the-app).

Note

The exchanged token is scoped to the specific app, so you can't use it to call other Azure Databricks APIs. The `scope` parameter in the token exchange request must match or be a superset of the scopes configured for the app in [user authorization](<../auth/02_User_authorization.md#user-authorization>).
