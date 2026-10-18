---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/tokens/05_Review_token_auto_scoping_status"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and revoke personal access tokens - Review token auto-scoping status

[← Monitor and revoke tokens in your workspace](<04_Monitor_and_revoke_tokens_in_your.md>) · [overview ↑](<_index.md>) · section 5/5 of [Monitor and revoke personal access tokens](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Manage access authentication for Azure Databricks REST API clients using personal access tokens (PATs).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens](https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can review a token's auto-scoping status, inferred scopes, and applied scopes using either the workspace UI or the Token API. For an overview of how auto-scoping works, see [Auto-scoping for personal access tokens](<../../23_Developers/pat/_index.md>).

For new tokens, you can view proposed scopes in the workspace UI. For existing tokens with all-APIs access, proposed scopes are available only through the API.

### Workspace UI

1. In your Azure Databricks workspace, click your username in the upper-right corner.
2. Click **Settings**.
3. In the left navigation pane, click **Developer**.
4. Click **Access Tokens** > **Manage**.
5. Review each token's auto-scoping status and its historical or applied scopes.

### API

Use `GET /api/2.0/token/list` to review inferred scopes and auto-scoping state.

**New tokens**: The response includes `inferred_scopes` showing the current inferred scopes and `autoscope_state` showing the current auto-scoping state.

```json
{
  "token_infos": [
    {
      "token_id": "<token-id>",
      "comment": "example autoscoping completed PAT",
      "scopes": ["authentication"],
      "autoscope_state": "AUTOSCOPE_STATE_COMPLETED",
      "inferred_scopes": ["authentication"]
    }
  ]
}
```

**Existing tokens**: The response includes a `backfill_scopes` field showing scopes inferred from historical API usage.

```json
{
  "token_infos": [
    {
      "token_id": "<token-id>",
      "comment": "example existing all-apis PAT",
      "backfill_scopes": ["authentication"]
    }
  ]
}
```
