---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/single_use_tokens"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/single-use-tokens"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Single-use refresh tokens

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/single-use-tokens)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to override the OAuth token lifetime policy and configure single-use refresh tokens for partner OAuth applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/single-use-tokens](https://learn.microsoft.com/en-us/azure/databricks/integrations/single-use-tokens); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains single-use refresh tokens for OAuth applications integrated with Azure Databricks and describes how to configure them using the Azure Databricks API. Single-use refresh tokens enhance security by requiring token rotation after each use.

## What are single-use refresh tokens?

Custom and published application integrations use single-use refresh tokens (also called refresh token rotation) in the user-to-machine (U2M) authentication flow. They enhance OAuth security by allowing each refresh token to be used only once. When a client application uses a refresh token to get new access credentials, Azure Databricks issues a new refresh token and invalidates the old one.

Single-use refresh tokens are enabled by default for:

- [Tableau Desktop](<tableau/_index.md>)
- [Power BI Desktop](<desktop/_index.md>)
- [Power BI service](<service/_index.md>)

For most other published apps and custom OAuth integrations, use the Azure Databricks API to enable this feature.

Most modern OAuth client applications handle single-use refresh tokens automatically with no behavioral changes for end users. Not all client applications support this feature. If a client application doesn't work correctly with single-use refresh tokens enabled, you can disable the feature to revert to multi-use refresh tokens.

## Configure single-use refresh tokens

You can configure single-use refresh tokens through the Databricks API or the [Databricks CLI](https://github.com/databricks/cli). For more information on the API, see the [Azure Databricks API documentation](https://docs.databricks.com/api/account/customappintegration/create). For more information on the Databricks CLI, see [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

To enable single-use refresh tokens and set the OAuth session time-to-live (TTL), specify the `enable_single_use_refresh_tokens` and `absolute_session_lifetime_in_minutes` fields under `token_access_policy`.

### Databricks API

```json
{
  "confidential": true,
  "name": "Example Tableau Server",
  "redirect_urls": ["https://example.online.tableau.com/auth/add_oauth_token"],
  "scopes": ["all-apis", "offline_access"],
  "token_access_policy": {
    "access_token_ttl_in_minutes": 60,
    "refresh_token_ttl_in_minutes": 1440,
    "enable_single_use_refresh_tokens": true,
    "absolute_session_lifetime_in_minutes": 43200
  }
}
```

### Databricks CLI

```bash
databricks account custom-app-integration update <app_integration_id> --json '{
    "token_access_policy": {
      "access_token_ttl_in_minutes": 60,
      "refresh_token_ttl_in_minutes": 1440,
      "enable_single_use_refresh_tokens": true,
      "absolute_session_lifetime_in_minutes": 43200
    }
}'
```
