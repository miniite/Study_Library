---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/64_Account_level_services_Account_lev"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - Account-level token and settings events

[← Account-level services - Account-level user and group management events](<63_Account_level_services_Account_lev.md>) · [Account-level services - Service principal credentials events →](<65_Account_level_services_Service_pri.md>) · section 64/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 64/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are related to token management and account settings.

These events are logged under the `service_name` of `accounts`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `accountIpAclsValidationFailed` | IP permissions validation fails. Returns statusCode 403. | - `sourceIpAddress` - `user`: logged as an email address |
| `deleteSetting` | Account admin removes a setting from the Azure Databricks account. | - `settingKeyTypeName` - `settingKeyName` - `settingTypeName` - `settingName` - `settingValueForAudit` |
| `garbageCollectDbToken` | A user runs a garbage collect command on expired tokens. | - `tokenExpirationTime` - `tokenClientId` - `userId` - `tokenCreationTime` - `tokenFirstAccessed` - `tokenHash` |
| `generateDbToken` | User generates a token from User Settings or when the service generates the token. | - `tokenExpirationTime` - `tokenCreatedBy` - `tokenHash` - `userId` |
| `setSetting` | An account admin updates an account-level setting. | - `settingKeyTypeName` - `settingKeyName` - `settingTypeName` - `settingName` - `settingValueForAudit` |
