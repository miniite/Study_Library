---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pat/01_Create_personal_access_tokens_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with Azure Databricks personal access tokens (legacy) - Create personal access tokens for workspace users

[← overview](<_index.md>) · [Create personal access tokens for service principals →](<02_Create_personal_access_tokens_for.md>) · section 1/4 of [Authenticate with Azure Databricks personal access tokens (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to set up Azure Databricks authentication by using Azure Databricks personal access tokens (PATs).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a personal access token for your Azure Databricks workspace user, do the following:

1. In your Azure Databricks workspace, click your username in the top bar and select **Settings**.
2. Click **Developer**.
3. Next to **Access tokens**, click **Manage**.
4. Click **Generate new token**.
5. Enter a name that helps you identify this token later.
6. Set the token's lifetime in days. See [Set the maximum lifetime of new personal access tokens](<../../26_Security_compliance/tokens/_index.md>).
7. Select a scope type and add API scopes. Select **BI Tools** for tools that connect to Databricks SQL warehouses such as Tableau or Power BI, or select **Other APIs** to choose scopes manually. See [Scoped personal access tokens](#scoped-pat).
8. To enable auto-scoping for this token, turn on **Auto-scope tokens**. Auto-scoping automatically narrows the token's scopes to the APIs it uses, applying the `all-apis` scope temporarily during the observation period. This option appears only when an admin has enabled the auto-scoping preview for your workspace, and auto-scoping applies only to tokens with a lifetime longer than 30 days. See [Auto-scoping for personal access tokens](#autoscoping).
9. Click **Generate**.
10. Copy the displayed token to a secure location, then click **Done**. Save the token securely and don't share it. If you lose it, you must create a new token.

If you can't create or use tokens, your workspace administrator might have disabled tokens or not granted you permission. See your workspace administrator or the following:

- [Enable or disable personal access token authentication for the workspace](<../../26_Security_compliance/tokens/_index.md>)
- [Personal access token permissions](<../../26_Security_compliance/api_access_permissions.md#pat>)

### Scoped personal access tokens

Scoped personal access tokens restrict a token's permissions to specific API operations. Instead of granting full workspace access, you assign one or more API scopes, such as `sql`, `unity-catalog`, or `scim`, that limit which REST API operations the token can call.

Warning

Tokens with the `authentication` scope can create new tokens with any scope. Grant this scope only to tokens that need to manage other tokens.

To create a scoped token in the workspace UI, select a scope type and add API scopes when you generate a new token. Select **BI Tools** for tools that connect to Databricks SQL warehouses such as Tableau or Power BI, or select **Other APIs** to choose scopes manually.

For a complete list of scopes and their associated API operations, see [API scopes](https://docs.databricks.com/api/workspace/api/scopes).

### Auto-scoping for personal access tokens

Auto-scoping automatically narrows a token's permissions to only the APIs it actively uses. Azure Databricks observes the token's API usage over a 30-day period, then applies the inferred scopes. Auto-scoping runs one time per token. During the observation period, the token keeps full workspace access (the `all-apis` scope). Azure Databricks sends a reminder email 7 days before enforcement and an enforcement email when the inferred scopes are applied.

### Auto-scoping controls

- **Workspace preview** (admin-controlled): An admin enables or disables the auto-scoping preview for the whole workspace from the account console or workspace **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).
- **Per-token setting** (`autoscope_enabled`): When the preview is enabled, each token opts in or out individually at creation time.

Auto-scoping applies only to tokens with a lifetime longer than 30 days. This includes new tokens created with auto-scoping enabled and existing long-lived tokens. For an existing eligible token, the 30-day observation period starts when an admin enables the preview. Azure Databricks applies the inferred scopes at the end of that period and sends a reminder email 7 days before enforcement, the same schedule as a newly created auto-scoped token.

### Opt out of auto-scoping

- **One token, before enforcement**: Set the token to specific scopes in the workspace UI (**Settings** > **Developer** > **Access Tokens** > **Manage**, then click **Update token**) or with the Token API (see [Update the scopes of a personal access token](#update-scopes)). Setting specific scopes stops auto-scoping permanently for that token. Setting the token back to the `all-apis` scope (an empty `scopes` array) is a no-op and does *not* stop auto-scoping. To keep a token with full `all-apis` access that never auto-scopes, create a new token with auto-scoping disabled.
- **The whole workspace**: Ask an admin to turn off the auto-scoping preview on the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

After enforcement completes, auto-scoping does not run again for that token, so you can set its scopes freely, including back to `all-apis`.

Note

The workspace UI opt-out works only for a token you own. To opt out a service principal's token, set its scopes with the `PATCH /api/2.0/token/{token_id_sha256}` request instead.

To review auto-scoping status and inferred scopes for your tokens, see [Review token auto-scoping status](<../../26_Security_compliance/tokens/05_Review_token_auto_scoping_status.md#review-token-auto-scoping-status>).
