---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/manage_oauth"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/manage-oauth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Override partner OAuth token lifetime policy

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/manage-oauth)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to override the OAuth token lifetime policy for partner OAuth applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/manage-oauth](https://learn.microsoft.com/en-us/azure/databricks/integrations/manage-oauth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to override the OAuth token lifetime policy for existing partner OAuth applications.

To configure single-use refresh tokens for enhanced security, see [Single-use refresh tokens](<single_use_tokens.md>).

Note

Updates to partner OAuth applications can take 30 minutes to process.

## Prerequisites

Before you override the OAuth token lifetime policy, do the following:

- [Install the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) and [set up authentication between the Databricks CLI and your Databricks account](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication).
- [Locate your account ID](<../25_Administration/account_settings.md#account-id>).
- Locate the integration ID of the OAuth application you want to modify.

  - For dbt Core, Power BI, Tableau Desktop, or Tableau Cloud, run the following command:

  ```
  databricks account published-app-integration list
  ```

  - For Tableau Server, run the following command:

  ```
  databricks account custom-app-integration list
  ```

  The unique integration ID for each OAuth application is returned.

## Override the default token lifetime policy for dbt Core, Power BI, Tableau Desktop, or Tableau Cloud

To override the default token lifecycle policy (`token_access_policy`) for dbt Core, Power BI, Tableau Desktop, or Tableau Cloud, run the following command:

```
databricks account published-app-integration update <integration-id> --json '{"token_access_policy": {"access_token_ttl_in_minutes": <new-access-token-ttl>,"refresh_token_ttl_in_minutes":<new-refresh-token-ttl>}}'
```

- Replace `<integration-id>` with the integration ID for your OAuth application. For example, `c1b137c2-b832-1abc-ad12-995a0209e213`.
- Replace `<new-access-token-ttl>` with the new access token lifetime.
- Replace `<new-refresh-token-ttl>` with the new refresh token lifetime.

## Override the default token lifetime policy for Tableau Cloud or Tableau Server

To override the default token lifecycle policy (`token_access_policy`) for Tableau Cloud or Tableau Server, run the following command:

```
databricks account custom-app-integration update <integration-id> --json '{"token_access_policy": {"access_token_ttl_in_minutes": <new-access-token-ttl>,"refresh_token_ttl_in_minutes":<new-refresh-token-ttl>}}'
```

- Replace `<integration-id>` with the integration ID of the OAuth application you want to modify.
- Replace `<new-access-token-ttl>` with the new access token lifetime.
- Replace `<new-refresh-token-ttl>` with the new refresh token lifetime.
