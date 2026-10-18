---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/03_Workspace_level_events_Token_manag"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Token management events

[← Workspace-level events - User and group management events](<02_Workspace_level_events_User_and_gr.md>) · [Workspace-level events - IP access list events →](<04_Workspace_level_events_IP_access_l.md>) · section 3/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are related to token management.

These events are logged under the `service_name` of `accounts`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `autoScopeDbToken` | A batch operation reduces token scopes as part of automated scope enforcement. | - `token_infos.scope` - `token_infos.token_hash` - `token_partition_id.workspaceId` - `token_partition_id.accountId` - `run_mode` |
| `changeDbTokenAcl` | Permissions on an access token are changed. | - `shardName` - `targetUserId` - `resourceId` - `aclPermissionSet` |
| `changeDbTokenState` | A Databricks access token is disabled. | - `tokenHash` - `tokenState` - `userId` |
| `garbageCollectDbToken` | A user runs a garbage collect command on expired tokens. | - `tokenExpirationTime` - `tokenClientId` - `userId` - `tokenCreationTime` - `tokenFirstAccessed` - `tokenHash` |
| `generateDbToken` | When someone generates a token from User Settings or when the service generates the token. | - `tokenExpirationTime` - `tokenCreatedBy` - `tokenHash` - `userId` |
| `reachMaxQuotaDbToken` | When the current number of non-expired tokens exceeds the token quota. |  |
| `revokeDbToken` | A user's token is dropped from a workspace. Can be triggered by a user being removed from the Databricks account. | - `userId` - `tokenHash` |
| `revokeOutOfQuotaDbToken` | A Databricks access token is revoked because the token quota was exceeded. |  |
| `updateDbToken` | A Databricks access token is updated. | - `token.scopes` - `token_id` |
| `updateOnBehalfOfToken` | An on-behalf-of token is updated. | - `token.created_by_id` - `token.owner_id` - `token.scopes` - `token.token_id` |
