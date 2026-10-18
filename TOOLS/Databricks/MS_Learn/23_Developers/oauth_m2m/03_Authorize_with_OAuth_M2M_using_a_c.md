---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_m2m/03_Authorize_with_OAuth_M2M_using_a_c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authorize service principal access to Azure Databricks with OAuth - Authorize with OAuth M2M using a client ID and secret - Step 1: Create an OAuth secret

[← Authenticate as a service principal using OAuth OBO](<02_Authenticate_as_a_service_principa.md>) · [Authorize with OAuth M2M using a client ID and secret - Step 2: Use OAuth authorization →](<04_Authorize_with_OAuth_M2M_using_a_c.md>) · section 3/6 of [Authorize service principal access to Azure Databricks with OAuth](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to set up OAuth authentication and authorization for Databricks on your cloud account with a Databricks service principal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To authorize access to your Azure Databricks resources with OAuth, you must create an OAuth secret. The secret is used to generate OAuth access tokens for authentication. A service principal can have up to five OAuth secrets, and each secret can be valid for up to two years.

Account admins and workspace admins can create an OAuth secret for a service principal.

1. Click your username in the top bar and select **Settings**.
2. Click the **Identity and access** tab.
3. Next to **Service principals**, click **Manage**.
4. Select the service principal.
5. Click the **Secrets** tab.
6. Click **Generate secret**.
7. Set the secret’s lifetime in days (maximum 730 days).
8. Under **Scopes**, select the API scopes the secret can use. To restrict the secret, search for and select one or more scopes, such as `sql` or `jobs`. To let the secret access every API the service principal is authorized for, select **all APIs** (not recommended). See  [Scoped OAuth secrets](#scoped-oauth).
9. Click **Generate**.
10. Copy the displayed secret and client ID, then click **Done**. The secret is shown only once. The client ID is the same as the service principal’s application ID.

Account admins can also create an OAuth secret from the account console. From the **User management** tab, select the service principal, then go to the **Credentials & secrets** tab.

Note

To enable the service principal to use clusters or SQL warehouses, you must give the service principal access to them. See [Compute permissions](<../../18_Compute/clusters_manage/_index.md>) or [Manage a SQL warehouse](<../../18_Compute/create/_index.md>).

#### Scoped OAuth secrets

By default, an OAuth secret can access every API the service principal is authorized for (`all-apis`). A scoped secret restricts access to a specific set of API scopes, such as `sql`, `jobs`, or `unity-catalog`. An OAuth access token minted from a scoped secret can't exceed the secret’s scopes, which limits the impact if the secret is leaked or misused. Databricks recommends binding each secret to only the scopes its integration needs.

A secret created without scopes, including every existing secret, keeps `all-apis` access and behaves as before.

Scopes are set when you generate the secret and can’t be changed afterward. To use different scopes, generate a new secret. In the **Secrets** table, click **Clone** on an existing secret to create a new one with the same scopes and lifetime.

Warning

A secret with the `authentication` scope can create new tokens with any scope. Bind this scope only to secrets that manage other credentials.

For the full list of scopes and the API operations each one covers, see [API scopes](https://docs.databricks.com/api/workspace/scopes).
