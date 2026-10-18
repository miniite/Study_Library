---
id: "TOOLS/Databricks/MS_Learn/19_Apps/auth/03_Authentication_methods"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/auth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure authorization in a Databricks app - Authentication methods

[← User authorization](<02_User_authorization.md>) · [overview ↑](<_index.md>) · section 3/3 of [Configure authorization in a Databricks app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Databricks Apps uses OAuth 2.0 to authorize access through a service principal (app authorization) or the scopes of the signed-in user (user authorization).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/auth](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/auth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To obtain tokens for Databricks Apps, both users and service principals authenticate using standard OAuth 2.0 flows. The method depends on whether the caller is a user or an automated workload.

For workspace login (users only):

- **Single sign-on (SSO):** Users authenticate through your identity provider when single sign-on (SSO) is configured.
- **One-time password (OTP):** Users receive a temporary password if SSO isn’t configured.

For OAuth flows (apps and workloads):

- **[User-to-machine (U2M) OAuth](<../../23_Developers/oauth_u2m/_index.md>):** Users authenticate, and the resulting tokens enable user authorization so the app can act on behalf of the user.
- **[Machine-to-machine (M2M) OAuth](<../../23_Developers/oauth_m2m/_index.md>):** Service principals authenticate using client credentials or federation. These tokens underpin app authorization, where the app acts as itself instead of a user.

For instructions to call a Databricks app using token authentication, see [Connect to an API Databricks app using token authentication](<../connect_local/_index.md>).

## Compare and combine models

Databricks Apps can use app and user authorization independently or together. These models serve different purposes and are designed to work in parallel.

| Authorization model | When to use | Example use cases |
| --- | --- | --- |
| App authorization | When the app performs operations that don’t depend on the user’s identity | Writing logs, accessing shared configuration, calling external services |
| User authorization | When the app needs to access resources in the context of the current user | Querying Unity Catalog data, launching compute, enforcing row-level permissions |
| Both | When the app performs both shared and user-specific operations | Logging metrics with app identity, querying filtered data with user identity |
