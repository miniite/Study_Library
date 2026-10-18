---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/tokens/03_Set_the_maximum_lifetime_of_new_pe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and revoke personal access tokens - Set the maximum lifetime of new personal access tokens

[← Enable or disable personal access token authentication for the workspace](<02_Enable_or_disable_personal_access.md>) · [Monitor and revoke tokens in your workspace →](<04_Monitor_and_revoke_tokens_in_your.md>) · section 3/5 of [Monitor and revoke personal access tokens](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Manage access authentication for Azure Databricks REST API clients using personal access tokens (PATs).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens](https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, the maximum lifetime of new tokens is 730 days (two years). Set a shorter maximum token lifetime in your workspace using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) or the [Workspace configuration API](https://docs.databricks.com/api/workspace/workspaceconf). This limit applies only to new tokens.

Set `maxTokenLifetimeDays` to the maximum lifetime (in days) for new tokens, as an integer. For example:

### Databricks CLI

```bash
databricks workspace-conf set-status --json '{
  "maxTokenLifetimeDays": "90"
}'
```

### Workspace configuration API

```bash
curl -n -X PATCH "https://<databricks-instance>/api/2.0/workspace-conf" \
  -d '{
  "maxTokenLifetimeDays": "90"
  }'
```

### Terraform

To use the Databricks Terraform provider to manage the maximum lifetime for new tokens in a workspace, see [databricks\_workspace\_conf Resource](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/workspace_conf).

Setting `maxTokenLifetimeDays` to `"0"` removes any custom lifetime limit and reverts to the system default of 730 days (two years). Use this setting to disable a previously configured custom limit.

### Personal access token expiration notifications

Databricks sends email notifications to workspace users approximately seven days before their personal access tokens expire. Users must have email-based usernames to receive these notifications. Databricks groups all expiring tokens within the same workspace together in a single email.

#### Service principal token expiration notifications

For service principal tokens, Databricks sends expiration notifications to workspace admins. Notifications are only sent for service principal tokens with a lifetime greater than seven days that have been used at least once.

These notifications apply only to service principal tokens. Databricks doesn't send expiration notifications for service principal OAuth secrets. To avoid authentication failures, track each OAuth secret's lifetime and create a new secret before the current one expires. See  [Step 1: Create an OAuth secret](<../../23_Developers/oauth_m2m/_index.md>).
