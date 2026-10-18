---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_u2m/02_Manually_generate_OAuth_U2M_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-u2m"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authorize user access to Azure Databricks with OAuth - Manually generate OAuth U2M access tokens

[← Ways to authorize access to Azure Databricks resources + Automatic authorization with unified authentication](<01_Ways_to_authorize_access_to_Azure.md>) · [Manage your OAuth consent →](<03_Manage_your_OAuth_consent.md>) · section 2/3 of [Authorize user access to Azure Databricks with OAuth](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to set up OAuth user account authorization for Azure Databricks APIs, SDKs, and tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-u2m](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-u2m); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section is for users working with third-party tools or services that don't support the [Databricks unified authentication](<../unified_auth.md>) standard. If you need to manually generate, refresh, or use Azure Databricks OAuth tokens for OAuth U2M authentication, follow the steps in this section.

### Step 1: Generate a code verifier and challenge

To generate OAuth U2M access tokens manually, start by creating a *code verifier* and a matching *code challenge*. You'll use the challenge in Step 2 to get an authorization code, and the verifier in Step 3 to exchange that code for an access token.

Note

Follow the [OAuth PKCE standard](https://auth0.com/docs/get-started/authentication-and-authorization-flow/authorization-code-flow/call-your-api-using-the-authorization-code-flow):

- The code verifier is a cryptographically random string (43–128 characters) using characters `A–Z`, `a–z`, `0–9`, `-._~`.
- The code challenge is a Base64 URL-encoded SHA256 hash of the verifier.

For more information, see [Authorization Request](https://www.oauth.com/oauth2-servers/pkce/authorization-request/).

The following Python script generates a verifier and challenge. Although you can use them multiple times, Azure Databricks recommends generating a new pair each time you manually generate access tokens.

```python
import hashlib, base64, secrets, string

# Allowed characters for the code verifier, per PKCE spec
allowed_chars = string.ascii_letters + string.digits + "-._~"

# Generate a secure code verifier (43–128 characters)
code_verifier = ''.join(secrets.choice(allowed_chars) for _ in range(64))

# Create the SHA256 hash of the code verifier
sha256_hash = hashlib.sha256(code_verifier.encode()).digest()

# Base64-url-encode the hash and strip any trailing '=' padding
code_challenge = base64.urlsafe_b64encode(sha256_hash).decode().rstrip("=")

# Output values
print(f"code_verifier:  {code_verifier}")
print(f"code_challenge: {code_challenge}")
```

### Step 2: Generate an authorization code

To get a Azure Databricks OAuth access token, you must first generate an OAuth authorization code. This code expires immediately after use. You can generate the code at either the account or workspace level:

- **Account level:** Use to call both account-level and workspace-level REST APIs across all workspaces that your user can access.
- **Workspace level:** Use to call REST APIs within a single workspace.

Note

These examples use `databricks-cli` as the client ID. If you're not using a built-in Azure Databricks tool such as the CLI or SDKs, you must enable a custom OAuth application and use its `client_id` in your requests. See [Enable or disable partner OAuth applications](<../../24_Technology_partners/enable_disable_oauth.md>).

#### Generate an account-level authorization code

1. [Locate your account ID](<../../25_Administration/account_settings.md#account-id>).
2. In your browser, navigate to the URL with the following replacements:

   - `<account-id>`: Your Azure Databricks account ID
   - `<redirect-url>`: A local redirect URI (for example, `http://localhost:8020`)
   - `<state>`: Any plain-text string to validate the response
   - `<code-challenge>`: The code challenge from Step 1

   ```
   https://accounts.azuredatabricks.net/oidc/accounts/<account-id>/v1/authorize
   ?client_id=databricks-cli
   &redirect_uri=<redirect-url>
   &response_type=code
   &state=<state>
   &code_challenge=<code-challenge>
   &code_challenge_method=S256
   &scope=all-apis+offline_access
   ```
3. Log in when prompted to access your Azure Databricks account.
4. After you sign in, the browser navigates to your redirect URL. If nothing is listening on that host and port (for example, `http://localhost:8020`), the page shows a connection error, which is expected. Copy the authorization code from the address bar. It's the substring after `code=` and before the next `&` in the query string.

   ```
   http://localhost:8020/?code=dcod...7fe6&state=<state>
   ```

   Verify that the `state` value matches what you originally provided. If it doesn’t, discard the code.
5. Continue to [Generate an account-level access token](#generate-token-account).

#### Generate a workspace-level authorization code

1. In your browser, navigate to the URL with the following replacements:

   - `<databricks-instance>`: Your `<databricks-instance>` with the Azure Databricks [workspace instance name](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `adb-1234567890123456.7.azuredatabricks.net`
   - `<redirect-url>`: A local redirect (for example, `http://localhost:8020`)
   - `<state>`: Any plain-text value for response validation
   - `<code-challenge>`: The challenge string from Step 1

   ```
   https://<databricks-instance>/oidc/v1/authorize
   ?client_id=databricks-cli
   &redirect_uri=<redirect-url>
   &response_type=code
   &state=<state>
   &code_challenge=<code-challenge>
   &code_challenge_method=S256
   &scope=all-apis+offline_access
   ```
2. Log in when prompted to access your Azure Databricks account.
3. After you sign in, the browser navigates to your redirect URL. If nothing is listening on that host and port (for example, `http://localhost:8020`), the page shows a connection error, which is expected. Copy the authorization code from the address bar. It’s the substring after `code=` and before the next `&` in the query string.

   ```
   http://localhost:8020/?code=dcod...7fe6&state=<state>
   ```

   Verify that the `state` value matches what you originally provided. If it doesn’t, discard the code.
4. Continue to [Generate a workspace-level access token](#generate-token-workspace).

Note

To generate a token scoped to a role, add `&assume_group=<group-id>` to the authorization URL, where `<group-id>` is the ID of the role's backing group. The resulting token authorizes all operations as the role. See [API (OAuth token exchange)](<../../26_Security_compliance/switch_roles.md#api-token>).

### Step 3: Exchange the authorization code for an access token

To exchange the authorization code for a Azure Databricks OAuth access token, choose the appropriate level:

- **Account level:** Use to call both account-level and workspace-level REST APIs across all workspaces your user can access.
- **Workspace level:** Use to call REST APIs within a single workspace.

#### Generate an account-level access token

1. Use `curl` to exchange the account-level authorization code for an OAuth access token.

   Replace the following in the request:

   - `<account-id>`: Your Azure Databricks account ID
   - `<redirect-url>`: The redirect URL from the previous step
   - `<code-verifier>`: The verifier you generated earlier
   - `<authorization-code>`: The authorization code from the previous step

   ```bash
   curl --request POST \
   https://accounts.azuredatabricks.net/oidc/accounts/<account-id>/v1/token \
   --data "client_id=databricks-cli" \
   --data "grant_type=authorization_code" \
   --data "scope=all-apis offline_access" \
   --data "redirect_uri=<redirect-url>" \
   --data "code_verifier=<code-verifier>" \
   --data "code=<authorization-code>"
   ```
2. Copy the `access_token` value from the response. For example:

   ```json
   {
     "access_token": "eyJr...Dkag",
     "refresh_token": "doau...f26e",
     "scope": "all-apis offline_access",
     "token_type": "Bearer",
     "expires_in": 3600
   }
   ```

   The token is valid for one hour.
3. Continue to [Step 4: Call a Azure Databricks REST API](#call-api).

#### Generate a workspace-level access token

1. Use `curl` to exchange the workspace-level authorization code for an OAuth access token.

   Replace the following in the request:

   - `<databricks-instance>`: Your `<databricks-instance>` with the Azure Databricks [workspace instance name](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `adb-1234567890123456.7.azuredatabricks.net`
   - `<redirect-url>`: The redirect URL from the previous step
   - `<code-verifier>`: The verifier you generated earlier
   - `<authorization-code>`: The workspace-level authorization code

   ```bash
   curl --request POST \
   https://<databricks-instance>/oidc/v1/token \
   --data "client_id=databricks-cli" \
   --data "grant_type=authorization_code" \
   --data "scope=all-apis offline_access" \
   --data "redirect_uri=<redirect-url>" \
   --data "code_verifier=<code-verifier>" \
   --data "code=<authorization-code>"
   ```
2. Copy the `access_token` value from the response. For example:

   ```json
   {
     "access_token": "eyJr...Dkag",
     "refresh_token": "doau...f26e",
     "scope": "all-apis offline_access",
     "token_type": "Bearer",
     "expires_in": 3600
   }
   ```

   The token is valid for one hour.

### Step 4: Call a Azure Databricks REST API

Use the access token to call account-level or workspace-level REST APIs, depending on its scope. To call account-level APIs, your Azure Databricks user must be an account admin.

#### Example account-level REST API request

This example uses `curl` along with `Bearer` authentication to get a list of all workspaces associated with an account.

- Replace `<oauth-access-token>` with the account-level OAuth access token.
- Replace `<account-id>` with your account ID.

```bash
export OAUTH_TOKEN=<oauth-access-token>

curl --request GET --header "Authorization: Bearer $OAUTH_TOKEN" \
"https://accounts.azuredatabricks.net/api/2.0/accounts/<account-id>/workspaces"
```

#### Example workspace-level REST API request

This example uses `curl` along with `Bearer` authentication to list all available clusters in the specified workspace.

- Replace `<oauth-access-token>` with the account-level or workspace-level OAuth access token.
- Replace `<databricks-instance>` with the Azure Databricks [workspace instance name](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `adb-1234567890123456.7.azuredatabricks.net`.

```bash
export OAUTH_TOKEN=<oauth-access-token>

curl --request GET --header "Authorization: Bearer $OAUTH_TOKEN" \
"https://<databricks-instance>/api/2.0/clusters/list"
```
