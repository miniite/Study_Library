---
id: "TOOLS/Databricks/MS_Learn/19_Apps/connect_local/02_Specify_OAuth_scopes_for_user_auth"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connect-local"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to an API Databricks app using token authentication - Specify OAuth scopes for user authorization

[← Requirements + Authentication methods](<01_Requirements_Authentication_method.md>) · [Troubleshooting →](<03_Troubleshooting.md>) · section 2/4 of [Connect to an API Databricks app using token authentication](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to connect to your Azure Databricks app APIs using token-based authentication from local machines, external applications, and other apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connect-local](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connect-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your app uses [user authorization](<../auth/02_User_authorization.md#user-authorization>), your access token must include scopes that are a superset of the scopes configured for the app. If the token doesn't have the required scopes, requests can fail with 401 or 403 errors.

A token generated using the Databricks CLI includes the `all-apis` scope by default, which satisfies the user authorization requirements for any app:

```bash
databricks auth token --profile my-env
```

To request specific scopes instead of `all-apis`, you can manually request an access token with explicit scopes using a custom OAuth flow. For example, the following request explicitly requests an access token with the `sql`, `files`, and `genie` scopes:

```bash
curl --request POST \
https://<databricks-instance>/oidc/v1/token \
--data "client_id=databricks-cli" \
--data "grant_type=authorization_code" \
--data "redirect_uri=<redirect-url>" \
--data "code_verifier=<code-verifier>" \
--data "code=<authorization-code>" \
--data "scope=sql+files+genie"
```

For full instructions, see [Manually generate OAuth U2M access tokens](<../../23_Developers/oauth_u2m/_index.md>).

## Send requests to the app

When you call your app's API endpoints, include the Bearer token in the Authorization header and replace `<your-endpoint>` with your app's actual API path:

### CURL

```bash
curl "https://<app-name>-<id>.<region>.databricksapps.com/api/<your-endpoint>" \
     -H "Authorization: Bearer <YOUR_TOKEN>"
```

### Python with requests

```python
import requests

response = requests.get(
    "https://<app-name>-<id>.<region>.databricksapps.com/api/<your-endpoint>",
    headers={"Authorization": f"Bearer {token}"}
)
```

### Python with SDK

```python
from databricks.sdk import WorkspaceClient
import requests

wc = WorkspaceClient()
headers = wc.config.authenticate()

response = requests.get(
    "https://<app-name>-<id>.<region>.databricksapps.com/api/<your-endpoint>",
    headers=headers
)
```

## Security considerations

When you connect to apps from your local environment, follow these security best practices:

- Never hardcode access tokens in your source code. Use environment variables or secure credential stores.
- Refresh tokens regularly to minimize security risks if they are compromised.
- Avoid logging access tokens or sensitive data in your application logs.
