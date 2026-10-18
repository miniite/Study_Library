---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/62_Account_level_services_Account_lev"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - Account-level authentication events

[← Account-level services - Federation policy events](<61_Account_level_services_Federation.md>) · [Account-level services - Account-level user and group management events →](<63_Account_level_services_Account_lev.md>) · section 62/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 62/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are related to account console authentication.

These events are logged under the `service_name` of `accounts`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `accountInHouseOAuthClientAuthentication` | An OAuth client is authenticated. | - `endpoint` - `user`: logged as an email address - `authenticationMethod` |
| `accountLoginCodeAuthentication` | A user's account login code is authenticated. | - `user` |
| `accountlessToAccountLoginAuthentication` | A user logs in through the accountless-to-account upgrade flow. | - `user` - `authenticationMethod` |
| `deletePasskeyCredential` | A user deletes a passkey credential. | - `credential_id` |
| `deleteTotpCredential` | A user deletes a TOTP authenticator app setup key. |  |
| `login` | A user logs into the account console. | - `user` - `authenticationMethod` |
| `logout` | A user logs out of the account console. | - `user` |
| `mfaLogin` | A user logs in to the account console using multi-factor authentication. | - `user` - `authenticationMethod` |
| `mintOAuthAuthorizationCode` | Recorded when in-house OAuth authorization code is minted at the account level. | - `client_id` |
| `mintOAuthToken` | An account-level OAuth token is issued to the service principal. | - `grant_type` - `scope` - `expires_in` - `client_id` |
| `multiFactorAuthenticationLogin` | A user logs in to the account console using multi-factor authentication. | - `user` - `authenticationMethod` |
| `multiFactorAuthenticationUpdateUserAuthPolicy` | A user's multi-factor authentication policy is updated. | - `user_mfa_state` - `user_id` |
| `oidcBrowserLogin` | A user logs into their account with the OpenID Connect browser workflow. | - `user` |
| `oidcTokenAuthorization` | An OIDC token is authenticated for an account admin login. | - `user` - `authenticationMethod` |
| `registerPasskeyCredential` | A user registers a passkey credential for multi-factor authentication. |  |
| `registerTotpCredential` | A user registers a TOTP authenticator app credential for multi-factor authentication. |  |
| `skipRegistration` | A user skips multi-factor authentication registration. |  |
| `tokenLogin` | A user logs into Databricks using a token. | - `tokenId` - `user` - `authenticationMethod` |
