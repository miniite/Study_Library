---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/01_Workspace_level_events_Authenticat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Authentication events

[← overview](<_index.md>) · [Workspace-level events - User and group management events →](<02_Workspace_level_events_User_and_gr.md>) · section 1/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are related to user authentication.

These events are logged under the `service_name` of `accounts`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `accountInHouseOAuthClientAuthentication` | An OAuth client is authenticated using an in-house OAuth token. | - `user` - `authenticationMethod` |
| `accountLoginCodeAuthentication` | A user's account login code is authenticated. | - `user` |
| `aadBrowserLogin` | A user logs in to Databricks using a Microsoft Entra ID browser workflow. | - `user` |
| `aadTokenLogin` | A user logs in to Databricks through the Microsoft Entra ID token. | - `user` |
| `jwtLogin` | User logs into Databricks using a JWT. | - `user` - `authenticationMethod` |
| `login` | User logs into the workspace. | - `user` - `authenticationMethod` |
| `logout` | User logs out of the workspace. | - `user` |
| `mfaAddKey` | User registers a new security key. |  |
| `mfaDeleteKey` | User deletes a security key. | - `id` |
| `mfaLogin` | User logs into Databricks using MFA. | - `user` - `authenticationMethod` |
| `mintOAuthAuthorizationCode` | An in-house OAuth authorization code is minted. | - `client_id` |
| `mintOAuthToken` | An in-house OAuth token is minted. | - `grant_type` - `scope` - `expires_in` - `client_id` |
| `multiFactorAuthenticationLogin` | A user logs in to Databricks using multi-factor authentication. | - `user` - `authenticationMethod` |
| `oidcBrowserLogin` | A user logs in to Databricks using an OpenID Connect browser workflow. | - `user` - `authenticationMethod` |
| `oidcTokenAuthorization` | When an API call is authorized through a generic OIDC/OAuth token. | - `user` - `authenticationMethod` |
| `samlLogin` | User logs in to Databricks through SAML SSO. | - `user` - `authenticationMethod` |
| `tokenLogin` | A user logs into Databricks using a token. | - `tokenId` - `user` - `authenticationMethod` |
| `workspaceLoginCodeAuthentication` | A user's workspace-scoped login code is authenticated. | - `user` - `authenticationMethod` |
