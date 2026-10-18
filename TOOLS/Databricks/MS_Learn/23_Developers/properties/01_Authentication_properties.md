---
id: "TOOLS/Databricks/MS_Learn/23_Developers/properties/01_Authentication_properties"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported connection properties - Authentication properties

[← overview](<_index.md>) · [Connection and proxy properties →](<02_Connection_and_proxy_properties.md>) · section 1/8 of [Supported connection properties](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Discover the connection properties supported by the Databricks JDBC Driver, version 3 and above.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following authentication properties are supported by the [Databricks JDBC Driver](<../jdbc_oss.md>). For details on configuring each authentication method, see [Authentication settings for the Databricks JDBC Driver](<../authentication_dd69d9/_index.md>). Properties are case insensitive.

| Property | Default value | Description |
| --- | --- | --- |
| `AuthMech` | Required | The authentication mechanism, where `3` specifies the mechanism is a Azure Databricks personal access token, and `11` specifies the mechanism is OAuth 2.0 tokens. Additional properties are required for each mechanism. See [Authentication settings for the Databricks JDBC Driver](<../authentication_dd69d9/_index.md>). |
| `Auth_AccessToken` | `null` | A Azure Databricks OAuth token or a JSON Web Token (JWT) from an external identity provider. Required when `Auth_Flow` is `0` (token pass-through). If you pass an external IdP token, Azure Databricks exchanges it for a Azure Databricks token using [token federation](<../oauth_federation.md>). |
| `Auth_Flow` | `0` | The OAuth2 authentication flow for the driver connection. This property is required if `AuthMech` is `11`. Valid values are `0` (token pass-through), `1` (M2M client credentials), `2` (U2M browser-based), and `3` (Azure managed identity). |
| `Auth_JWT_Alg` | `RS256` | The algorithm for private key JWT authentication. The supported algorithms are: RSA: RS256, RS384, RS512, PS256, PS384, PS512 and EC: ES256, ES384, ES512 |
| `Auth_JWT_Key_File` | `null` | The path to the private key file (PEM format) for JWT authentication. |
| `Auth_JWT_Key_Passphrase` | `null` | The passphrase for decrypting an encrypted private key. |
| `Auth_KID` | `null` | The Key Identifier (KID) required for JWT authentication. This is mandatory when using private key JWT. |
| `Auth_RefreshToken` | `null` | The OAuth2 refresh token used to retrieve a new access token. |
| `Auth_Scope` | `all-apis` | The authentication scope for OAuth2 flows. |
| `Azure_workspace_resource_id` | `null` | Your Azure Databricks workspace's Azure Resource ID. Required when `Auth_Flow` is `3` (Azure managed identity). |
| `AzureTenantId` | `null` | The Azure tenant ID for Azure-specific authentication. Required when using an Azure managed service principal with `Auth_Flow` set to `1`. |
| `EnableOIDCDiscovery` | `1` | If set to `1`, the OpenID Connect discovery URL is used. |
| `EnableTokenCache` | `1` | If set to `1`, enables caching of OAuth tokens to improve performance. Set to `0` to opt out of token caching for U2M (`Auth_Flow=2`) authentication. |
| `GoogleCredentialsFile` | `null` | The path to the JSON key file for Google Service account authentication. |
| `GoogleServiceAccount` | `null` | Enables authentication using a Google service account. |
| `OAuth2ClientId` | `null` | The OAuth2 client ID for authentication. Required when `Auth_Flow` is `1` (M2M). Set this to the service principal's **UUID** or **Application ID**. For `Auth_Flow` `3` (Azure managed identity), set this to the managed identity's **Client ID** (required only for user-assigned managed identities). For U2M (`Auth_Flow=2`), `databricks-sql-jdbc` is used by default. |
| `OAuth2ConnAuthAuthorizeEndpoint` | `null` | The authorization endpoint URL used in an OAuth2 flow. |
| `OAuth2ConnAuthTokenEndpoint` | `null` | The token endpoint URL for the OAuth2 flow. |
| `OAuth2RedirectUrlPort` | `8020` | The OAuth2 redirect URL port for browser-based authentication flows. |
| `OIDCDiscoveryEndpoint` | `null` | The OpenID Connect discovery URL for retrieving the OIDC configuration. |
| `OAuth2Secret` | `null` | The service principal's OAuth secret value. Required when `Auth_Flow` is `1` (M2M client credentials). |
| `TokenCachePassPhrase` | `null` | The passphrase to use for OAuth U2M token cache encryption. Required when `Auth_Flow` is `2` (U2M). This prevents repeated browser-based authentications by caching credentials. |
| `UID` | `null` | The username for authentication. Required when `AuthMech` is `3` (personal access token). Set this to the literal string `token`. |
| `PWD` or `password` | `null` | The password for authentication. Required when `AuthMech` is `3` (personal access token). Set this to your Azure Databricks personal access token value. |
| `UseJWTAssertion` | `false` | Enables private key JWT authentication for M2M use cases where client secret authentication is restricted. |
