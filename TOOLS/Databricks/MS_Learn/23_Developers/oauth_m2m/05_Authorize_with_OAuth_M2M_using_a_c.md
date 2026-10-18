---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_m2m/05_Authorize_with_OAuth_M2M_using_a_c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authorize service principal access to Azure Databricks with OAuth - Authorize with OAuth M2M using a client ID and secret - Manually generate OAuth M2M access tokens

[← Authorize with OAuth M2M using a client ID and secret - Step 2: Use OAuth authorization](<04_Authorize_with_OAuth_M2M_using_a_c.md>) · [Troubleshoot OAuth M2M authentication →](<06_Troubleshoot_OAuth_M2M_authenticat.md>) · section 5/6 of [Authorize service principal access to Azure Databricks with OAuth](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to set up OAuth authentication and authorization for Databricks on your cloud account with a Databricks service principal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section is for tools or services that don't support [Databricks unified authentication](<../unified_auth.md>). If you need to manually generate, refresh, or use Azure Databricks OAuth tokens for M2M authentication, follow these steps.

To generate an OAuth M2M access token, use the service principal’s client ID and OAuth secret. Each access token is valid for one hour. After it expires, request a new token. You can generate tokens at either the account or workspace level:

- **Account level:** Use to call both account-level and workspace-level REST APIs in accounts and workspaces the service principal can access. See [Generate an account-level access token](#create-token-in-account).
- **Workspace level:** Use to call REST APIs within a single workspace. See [Generate a workspace-level access token](#create-token-in-workspace).

#### Generate an account-level access token

Use an account-level token to call REST APIs for the account and any workspaces the service principal can access.

1. [Locate your account ID](<../../25_Administration/account_settings.md#account-id>).
2. Construct the token endpoint URL by replacing `<account-id>` in the following URL with your account ID.

   ```
   https://accounts.azuredatabricks.net/oidc/accounts/<my-account-id>/v1/token
   ```
3. Use `curl` to request an OAuth access token. Replace:

   - `<token-endpoint-URL>` with the URL above.
   - `<client-id>` with the service principal’s client ID (application ID).
   - `<client-secret>` with the service principal’s OAuth secret.

   ```bash
   export CLIENT_ID=<client-id>
   export CLIENT_SECRET=<client-secret>

     curl --request POST \
     --url <token-endpoint-URL> \
     --user "$CLIENT_ID:$CLIENT_SECRET" \
     --data 'grant_type=client_credentials&scope=all-apis'
   ```

   This generates a response similar to:

   ```json
   {
     "access_token": "eyJraWQiOiJkYTA4ZTVjZ…",
     "token_type": "Bearer",
     "expires_in": 3600
   }
   ```

   The `all-apis` scope requests an OAuth access token that allows the service principal to call any Databricks REST API it has permission to access.
4. Copy the `access_token` value from the response.

#### Generate a workspace-level access token

Use a workspace-level token only with REST APIs in that workspace.

1. Construct the token endpoint URL by replacing `<databricks-instance>` with your `<databricks-instance>` with the Azure Databricks [workspace instance name](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `adb-1234567890123456.7.azuredatabricks.net`:

   ```
   https://<databricks-instance>/oidc/v1/token
   ```
2. Use `curl` to request an OAuth access token. Replace:

   - `<token-endpoint-URL>` with the URL above.
   - `<client-id>` with the service principal’s client ID (application ID).
   - `<client-secret>` with the service principal’s OAuth secret.

   ```bash
   export CLIENT_ID=<client-id>
   export CLIENT_SECRET=<client-secret>

   curl --request POST \
   --url <token-endpoint-URL> \
   --user "$CLIENT_ID:$CLIENT_SECRET" \
   --data 'grant_type=client_credentials&scope=all-apis'
   ```

   This generates a response similar to:

   ```json
   {
     "access_token": "eyJraWQiOiJkYTA4ZTVjZ…",
     "token_type": "Bearer",
     "expires_in": 3600
   }
   ```
3. Copy the `access_token` value from the response.

Note

To generate a token for a serving endpoint, include the endpoint ID and action in your request. See [Fetch an OAuth token manually](<../../15_Machine_learning/query_route_optimization/_index.md>).

#### Assume a role

A service principal can assume a role when it requests a workspace-level access token. When a service principal assumes a role, the role's permissions replace the service principal's own. In Azure Databricks, a role is implemented as a group, and the service principal must have **Assume** permission on that group. For more information, see [Role-based access control (RBAC)](<../../26_Security_compliance/rbac.md>).

To assume a role, add the `assume_group` parameter to the token request:

```bash
export CLIENT_ID=<client-id>
export CLIENT_SECRET=<client-secret>

curl --request POST \
--url <token-endpoint-URL> \
--user "$CLIENT_ID:$CLIENT_SECRET" \
--data 'grant_type=client_credentials&scope=all-apis&assume_group=<group-id>'
```

Replace `<group-id>` with the numeric ID of the role's backing group.

Assuming a role has the following requirements and limitations:

- Supported only for workspace-level tokens. If you include `assume_group` in an account-level token request, the request fails.
- The service principal must have **Assume** permission on the group. If it does not, the request fails. To grant Assume, see [Manage permissions on a group](<../../25_Administration/manage_groups/_index.md>).

For more information about switching roles, see [Switch roles](<../../26_Security_compliance/switch_roles.md>).

#### Call a Azure Databricks REST API

Use the OAuth access token to call [account-level](https://docs.databricks.com/api/account) or [workspace-level](https://docs.databricks.com/api/workspace) REST APIs. To call account-level APIs, the service principal must be an account admin.

Include the token in the authorization header with `Bearer` authentication.

##### Example account-level REST API request

This example lists all workspaces for an account. Replace:

- `<oauth-access-token>` with the service principal’s OAuth access token.
- `<account-id>` with your account ID.

```bash
export OAUTH_TOKEN=<oauth-access-token>

curl --request GET --header "Authorization: Bearer $OAUTH_TOKEN" \
'https://accounts.azuredatabricks.net/api/2.0/accounts/<account-id>/workspaces'
```

##### Example workspace-level REST API request

This example lists all available clusters in a workspace. Replace:

- `<oauth-access-token>` with the service principal’s OAuth access token.
- `<databricks-instance>` with the Azure Databricks [workspace instance name](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `adb-1234567890123456.7.azuredatabricks.net`.

```bash
export OAUTH_TOKEN=<oauth-access-token>

curl --request GET --header "Authorization: Bearer $OAUTH_TOKEN" \
'https://<workspace-URL>/api/2.0/clusters/list'
```
