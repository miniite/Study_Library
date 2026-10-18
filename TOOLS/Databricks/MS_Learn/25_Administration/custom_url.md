---
id: "TOOLS/Databricks/MS_Learn/25_Administration/custom_url"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/custom-url"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Give your Azure Databricks account a custom URL

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/custom-url)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to assign a custom URL to your Databricks account to provide a single, branded entry point for all users and workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/custom-url](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/custom-url); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

A custom URL gives your Azure Databricks account a single, branded entry point (for example: `acme.databricks.com`) that replaces the collection of per-workspace URLs that account users navigate today. After enabling a custom URL, users can log in to their Azure Databricks account and move freely between workspaces and Genie One without reauthenticating.

## Eligibility

Eligible account admins can claim and enable a custom URL directly from the account console. The following eligibility requirements apply:

- Your account must be a paying, verified customer account.
- The account admin enabling the custom URL must have a non-reserved domain email address.

If you have previously been assigned a custom URL, it will appear automatically in your account settings. To rename your custom URL, contact your Azure Databricks account team.

Note

Azure Databricks reserves the right to change, reclaim, or revoke a custom URL at any time. Where possible, we provide advance notice and help coordinate a replacement.

## Requirements

- If your workspace uses Inbound Private Link, you can configure Inbound Private Link for custom URLs with context-based ingress policies to your [workspaces](<../26_Security_compliance/front_end_private_connect/_index.md>) and [account-level resources](<../26_Security_compliance/front_end_private_connect_account.md>).

The following partner connectors do not currently support custom URLs. Configure these connections using your account's legacy URL. All other connectors are supported.

- [Fabric connection to an Azure Databricks workspace](<../24_Technology_partners/fabric.md>)

## Assign a custom URL

Note

If you have previously been assigned a custom URL, it will appear automatically in your account settings. If you would like to rename your existing custom URL, contact your Azure Databricks account team.

1. In the account console, go to **Settings > Account settings**.
2. Click the **Claim your URL** button to enable the custom URL.
3. Optionally, enable the auto-redirect setting to automatically redirect all legacy workspace URLs to your Custom URL.

After you enable the custom URL, navigate to Genie One at `acme.azuredatabricks.net/one`. Users in your account can now access assets across any workspace they have access to without being prompted to log in again.

## Developer tooling support

The following Azure Databricks developer tools support custom URLs. Upgrade to at least the minimum version listed to ensure compatibility.

| Tool | Minimum version |
| --- | --- |
| CLI / DABs | 1.0.0 |
| Terraform | 1.114.0 |
| Go SDK | 0.130.0 |
| Python SDK | 0.103.0 |
| Java SDK | 0.105.0 |
| VS Code extension | 2.11.0 |

## What changes when you use a custom URL

Most Azure Databricks functionality works as-is when you start using a custom URL. The following applications and integrations require additional configuration.

### Unity Catalog connections with OAuth

For Unity Catalog connections that prompt users to sign in with OAuth through a customer-managed third-party application, add a callback URI that uses the custom URL to the application's allowed redirect URIs. Keep the callback URI that uses the workspace URL if users can still access that URL. The callback path varies by connection type. For example, for an [HTTP connection](<../06_Data_guides/http/_index.md>), add `https://<custom-url>/login/oauth/http.html` to the third-party application's redirect URL allowlist.

### Embedded dashboards for external users

To use your custom URL for dashboards embedded for external users, update your embedding application:

1. Replace the workspace-specific instance URL with your custom URL.
2. Add the target workspace ID to the `/oidc/v1/token` and `/api/2.0/lakeview/dashboards/<dashboard-id>/published/tokeninfo` requests using the `o=<workspace-id>` query parameter. Use `?o=<workspace-id>` when it is the first query parameter, or `&o=<workspace-id>` when the URL already has query parameters.

See [Use the example app to authenticate and generate tokens](<../16_Business_intelligence/external_embed/07_Step_4_Use_the_example_app_to_auth.md#step-4-use-the-example-app-to-authenticate-and-generate-tokens>) for complete Python and JavaScript examples.
