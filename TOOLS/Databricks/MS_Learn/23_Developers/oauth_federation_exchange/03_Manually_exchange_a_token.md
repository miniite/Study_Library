---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_federation_exchange/03_Manually_exchange_a_token"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-exchange"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with an identity provider token - Manually exchange a token

[← Implement a custom authorization provider](<02_Implement_a_custom_authorization_p.md>) · [overview ↑](<_index.md>) · section 3/3 of [Authenticate with an identity provider token](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to securely call a Databricks REST API using a token from a federated identity provider.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-exchange](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-exchange); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you aren't using the Databricks SDKs, CLI, or other tools that support unified authentication, you can manually exchange a JWT from your identity provider for a Databricks OAuth token. To do so, send a request to the Azure Databricks token endpoint using the OAuth 2.0 Token Exchange ([RFC 8693](https://www.rfc-editor.org/rfc/rfc8693.html)).

First obtain a federated JWT from your identity provider following their documentation. Then exchange the JWT for a Databricks OAuth token and use that token to access Databricks REST APIs:



### Exchange a federated JWT for a Databricks OAuth token

For account-wide federation policies, this command exchanges a federated JWT for a Databricks OAuth token:

```bash
curl --request POST https://<databricks-workspace-host>/oidc/v1/token \
  --data "subject_token=${FEDERATED_JWT_TOKEN}" \
  --data 'subject_token_type=urn:ietf:params:oauth:token-type:jwt' \
  --data 'grant_type=urn:ietf:params:oauth:grant-type:token-exchange' \
  --data 'scope=all-apis'
```

Tip

To access Databricks account resources, use the URL `https://<databricks-account-host>/oidc/accounts/<account-id>/v1/token`.

For service principal federation policies, include the client ID in the request:

```bash
curl --request POST https://<databricks-workspace-host>/oidc/v1/token \
  --data "client_id=${CLIENT_ID}" \
  --data "subject_token=${FEDERATED_JWT_TOKEN}" \
  --data 'subject_token_type=urn:ietf:params:oauth:token-type:jwt' \
  --data 'grant_type=urn:ietf:params:oauth:grant-type:token-exchange' \
  --data 'scope=all-apis'
```

Replace `CLIENT_ID` with the service principal UUID (for example, `7cb2f8a4-49a7-4147-83db-35cb69e5cede`).

If the token from your identity provider is valid and matches your federation policy, you receive a standard JSON response that includes a Databricks OAuth token in the `access_token` field. This OAuth token can be used to access Databricks APIs. The resulting Databricks OAuth token has the same expiration (`exp`) claim as the JWT provided in the `subject_token` parameter.

Example response:

```json
{
  "access_token": "eyJraWQ...odi0WFNqQw",
  "scope": "all-apis",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

### Use the OAuth token to call Databricks APIs

You can then use the resulting Databricks OAuth token as a bearer token to access Databricks APIs. For example, to call the Databricks SCIM Me API to retrieve your Databricks user and display name:

```bash
TOKEN='<your-databricks-oauth-token>'

curl --header "Authorization: Bearer $TOKEN" \
  --url https://${DATABRICKS_WORKSPACE_HOSTNAME}/api/2.0/preview/scim/v2/Me
```

The response should appear similar to the following:

```json
{
  "userName": "username@mycompany.com",
  "displayName": "Firstname Lastname"
}
```
