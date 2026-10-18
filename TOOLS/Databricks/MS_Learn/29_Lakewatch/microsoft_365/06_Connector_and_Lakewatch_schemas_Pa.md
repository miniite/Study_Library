---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/microsoft_365/06_Connector_and_Lakewatch_schemas_Pa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Microsoft 365 audit logs - Connector and Lakewatch schemas - Parser observables

[← Connector and Lakewatch schemas - Raw connector table schemas](<05_Connector_and_Lakewatch_schemas_Ra.md>) · [Frequently asked questions →](<07_Frequently_asked_questions.md>) · section 6/7 of [Microsoft 365 audit logs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Lakewatch provides an API connector to ingest audit logs from Microsoft 365.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each built-in parser extracts the fields listed below into `lw_observables`.

#### `microsoft365_audit_azure_active_directory`

Observables

| Field | Observable |
| --- | --- |
| `UserKey` | `username` |
| `UserId` | `username` |
| `ClientIP` | `ip` |
| `ClientIP` | `net_addr` |
| `AppAccessContext.CorrelationId` | `trace_id` |
| `Actor[].ID` | `username` |
| `ActorIpAddress` | `ip` |
| `Target[].ID` | `username` |

#### `microsoft365_audit_exchange`

Observables

| Field | Observable |
| --- | --- |
| `UserKey` | `username` |
| `UserId` | `username` |
| `ClientIP` | `ip` |
| `ClientIP` | `net_addr` |
| `AppAccessContext.CorrelationId` | `trace_id` |
| `MailboxOwnerUPN` | `username` |
| `MailboxOwnerUPN` | `email` |
| `MailboxOwnerSid` | `actor_id` |
| `MailboxOwnerMasterAccountSid` | `actor_id` |
| `LogonUserSid` | `actor_id` |
| `ClientIPAddress` | `ip` |
| `ClientIPAddress` | `net_addr` |
| `ClientMachineName` | `hostname` |
| `DestMailboxOwnerUPN` | `username` |
| `DestMailboxOwnerUPN` | `email` |
| `DestMailboxOwnerSid` | `actor_id` |
| `DestMailboxOwnerMasterAccountSid` | `actor_id` |
| `SendAsUserSmtp` | `email` |
| `SendOnBehalfOfUserSmtp` | `email` |

#### `microsoft365_audit_sharepoint`

Observables

| Field | Observable |
| --- | --- |
| `UserKey` | `username` |
| `UserId` | `username` |
| `ClientIP` | `ip` |
| `ClientIP` | `net_addr` |
| `AppAccessContext.CorrelationId` | `trace_id` |
| `SiteUrl` | `url` |
| `SourceRelativeUrl` | `url` |
| `DestinationRelativeUrl` | `url` |
| `UserSharedWith` | `username` |
| `SensitivityLabelOwnerEmail` | `email` |
| `ListUrl` | `url` |
| `TargetUserOrGroupName` | `email` |

#### `microsoft365_audit_general`

Observables

| Field | Observable |
| --- | --- |
| `UserKey` | `username` |
| `UserId` | `username` |
| `ClientIP` | `ip` |
| `ClientIP` | `net_addr` |
| `AppAccessContext.CorrelationId` | `trace_id` |

The `Audit.General` payload holds event keys that have no column in the common schema, so its shape varies by workload. The parser also scans the `payload` field and extracts `ip`, `domain`, `hostname`, `url`, `email`, `username`, `actor_id`, and `trace_id` values into `lw_observables` by matching subfield names.

#### `microsoft365_dlp_all`

Observables

| Field | Observable |
| --- | --- |
| `UserKey` | `username` |
| `UserId` | `username` |
| `ClientIP` | `ip` |
| `ClientIP` | `net_addr` |
| `AppAccessContext.CorrelationId` | `trace_id` |
| `SharePointMetaData.From` | `username` |
| `SharePointMetaData.From` | `email` |
| `SharePointMetaData.SiteCollectionUrl` | `url` |
| `SharePointMetaData.FileOwner` | `username` |
| `SharePointMetaData.FileOwner` | `email` |
| `SharePointMetaData.FilePathUrl` | `url` |
| `SharePointMetaData.DocumentLastModifier` | `username` |
| `SharePointMetaData.DocumentLastModifier` | `email` |
| `SharePointMetaData.DocumentSharer` | `username` |
| `SharePointMetaData.DocumentSharer` | `email` |
| `ExchangeMetaData.From` | `username` |
| `ExchangeMetaData.From` | `email` |
| `ExchangeMetaData.To[]` | `email` |
| `ExchangeMetaData.CC[]` | `email` |
| `ExchangeMetaData.BCC[]` | `email` |
| `EndPointMetaData.DeviceName` | `hostname` |
