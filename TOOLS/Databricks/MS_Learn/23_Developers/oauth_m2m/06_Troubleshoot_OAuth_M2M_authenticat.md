---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_m2m/06_Troubleshoot_OAuth_M2M_authenticat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authorize service principal access to Azure Databricks with OAuth - Troubleshoot OAuth M2M authentication

[← Authorize with OAuth M2M using a client ID and secret - Manually generate OAuth M2M access tokens](<05_Authorize_with_OAuth_M2M_using_a_c.md>) · [overview ↑](<_index.md>) · section 6/6 of [Authorize service principal access to Azure Databricks with OAuth](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to set up OAuth authentication and authorization for Databricks on your cloud account with a Databricks service principal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use these steps to fix the most common issues with Databricks OAuth M2M authentication for service principals.

### Quick checks

Start by verifying these common configuration issues that cause OAuth M2M authentication failures:

- **Credentials:** `DATABRICKS_CLIENT_ID` is set to the service principal's application ID (client ID), and `DATABRICKS_CLIENT_SECRET` is set to the OAuth secret value, both with no extra spaces.
- **Host:** `DATABRICKS_HOST` points to `https://accounts.azuredatabricks.net` for account operations or the target [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net` for workspace operations. Do not include `/api`.
- **Assignment:** The service principal is assigned to the target workspace.
- **Permissions:** The service principal has the required permissions on the target resource.
- **Conflicts:** No conflicting variables set such as `DATABRICKS_TOKEN`, `DATABRICKS_USERNAME`. Run `env | grep DATABRICKS` and unset conflicts.
- **Tools:** Use [unified authentication](<../unified_auth.md>) and current CLI or SDK versions.

### 401 Unauthorized

Likely causes and fixes:

- **Bad client ID or secret:** Re-copy `DATABRICKS_CLIENT_ID` and `DATABRICKS_CLIENT_SECRET`. Regenerate the secret if unsure.
- **Expired secret:** Create a new secret if the current one is expired.
- **Wrong token issuer:** For M2M, use the Databricks OAuth token endpoint, not your IdP or cloud token endpoint.
- **Host mismatch:** If you authenticate for workspace APIs, `DATABRICKS_HOST` must be the workspace URL you call.

### 403 Forbidden

Likely causes and fixes:

- **Missing resource permissions:** Grant the service principal `CAN USE` or `CAN MANAGE` on clusters or SQL warehouses, and the required object-level permissions for notebooks, jobs, or data objects.
- **No workspace assignment:** Assign the service principal to the workspace in the account console.
- **Admin API access:** For admin-only APIs, assign the service principal to the workspace admin group or grant account admin permissions.

### Configuration problems

Symptoms include timeouts, “host not found,” “account not found,” or “workspace not found.”

Fixes:

- **Host rules:** Use the account console URL for account APIs. Use the workspace URL for workspace APIs. Don't include the `/api` suffix.
- **Account ID:** Supply `DATABRICKS_ACCOUNT_ID` only for account-level operations. Use the UUID from the account console.
- **Profile selection:** If you use multiple profiles, pass `--profile <name>` or set `DATABRICKS_CONFIG_PROFILE`.

### Connectivity

If OAuth M2M authentication fails due to network issues, use these tests to verify that your environment can reach Databricks endpoints:

- **DNS:** `nslookup <your-host>` (should return IP addresses for the hostname)
- **TLS and reachability:** `curl -I https://<your-host>` (should return HTTP status 200, 401, or 403)
- **Corporate network:** Confirm that proxy or firewall rules allow HTTPS to Databricks endpoints

## Additional resources

- [Service principals](<../../25_Administration/service_principals.md>)
- Overview of the [Databricks identity model](<../../25_Administration/users_groups/_index.md>)
- Additional information about [authentication and access control](<../../26_Security_compliance/auth.md>)
