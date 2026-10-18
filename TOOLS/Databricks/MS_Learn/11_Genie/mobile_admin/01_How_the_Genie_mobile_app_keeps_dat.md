---
id: "TOOLS/Databricks/MS_Learn/11_Genie/mobile_admin/01_How_the_Genie_mobile_app_keeps_dat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/mobile-admin"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Administer the Genie mobile app - How the Genie mobile app keeps data secure

[← overview](<_index.md>) · [Baseline configuration recommendations →](<02_Baseline_configuration_recommendat.md>) · section 1/4 of [Administer the Genie mobile app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - How to configure and deploy the Databricks Genie mobile app for your organization, including network security, authentication, MDM integration, and baseline security recommendations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/mobile-admin](https://learn.microsoft.com/en-us/azure/databricks/genie-one/mobile-admin); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Genie mobile app does not bypass existing Azure Databricks governance. Users inherit the same data permissions and access controls as in the web version of Azure Databricks.

### Identity and access

- Access to Genie One is workspace-scoped and data is governed by Unity Catalog. Users see only workspaces where they have at least Consumer access. Row-level and column-level security continues to apply. See [What is consumer access?](<../consumers.md>).
- Enabling the preview at the account level does not grant any user access. It only allows the official app to authenticate against your account. Membership and entitlements still come from your existing user-management process.
- The app uses the same authentication flow as a browser. It is a first-party OAuth client, so you do not need a separate IdP application registration. See [Authentication and access control](<../../26_Security_compliance/auth.md>).

- The app uses the same authentication flow as the web experience. It is a first-party OAuth client that signs in through `login.databricks.com` with Microsoft Entra ID. Existing MFA, conditional-access, and device-posture policies all continue to apply.

### Sign in with a workspace URL

When users open the app, they can select **Log in** to use the standard flow, or **Enter workspace link** to enter a workspace URL and sign in directly to that workspace. Signing in with a workspace URL connects to the workspace without first signing in to the account. Use it when the standard sign-in flow fails, such as in the following scenarios:

- **Email verification can't be completed**: A user might not be able to receive the one-time password (OTP) required for account-level sign-in. For example, it might be sent to an address with no mailbox. If the user's workspace has SSO configured, they can sign in with the workspace URL to authenticate through SSO instead of the account-level flow. This workaround doesn't apply to workspaces that use email sign-in, since those workspaces still require an email OTP.

Workspace access controls and Unity Catalog governance still apply.

### Device safeguards

- Tokens are encrypted with automatic rotation. Only the authenticated device can access Genie One.
- Authentication uses Microsoft Entra ID, including SSO and factors such as biometrics (face or fingerprint).

### Network and infrastructure

The Genie app does not use a separate mobile data plane:

- The app uses HTTPS to reach the same workspace and account URLs as a browser. There are no mobile-only endpoints and no unauthenticated APIs.
- Existing network and DLP controls still apply, including IP access lists, context-based ingress, Private Link, mobile VPN, and on-device DLP.
- Genie Mobile supports workspaces with the [compliance security profile](<../../26_Security_compliance/security_profile.md>) enabled. Data in compliance security profile workspaces does not move or leave the region, consistent with web browser access.
