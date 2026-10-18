---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/25_Workspace_level_events_Request_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Request for access events

[← Workspace-level events - Data monitoring events](<24_Workspace_level_events_Data_monito.md>) · [Workspace-level events - Domains events →](<26_Workspace_level_events_Domains_eve.md>) · section 25/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 25/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [access request destinations (Public Preview)](<../../27_Unity_Catalog/access_request_destinations.md>).

These events are logged under the `service_name` of `request-for-access`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `updateAccessRequestDestinations` | A user updates access request destinations for a Unity Catalog securable. | - `destinations` - `securable` |
| `getAccessRequestDestinations` | A user gets access request destinations for a Unity Catalog securable. | - `full_name` - `securable_type` |
| `listDestinations` | A user gets access request destinations for a Unity Catalog securable. This is a legacy version of the `getAccessRequestDestinations` action. | - `securable` |
| `getStatus` | A user gets status information for a Unity Catalog securable. Request for access is considered enabled for a Unity Catalog securable if at least one access request destination exists. | - `securable` |
| `batchCreateAccessRequests` | A user requests access for one or more Unity Catalog securables. | - `requests` |
| `requestAccess` | A user requests access for a single Unity Catalog securable. This is a legacy version of the `batchCreateAccessRequests` action. | - `behalf_of` - `comment` - `privileges` - `securable` |
| `updateDefaultDestinationStatus` | A user updates the status of a workspace-level setting that controls whether all Unity Catalog securables have a default destination assigned. | none |
| `getDefaultDestinationStatus` | A user gets the status of the default destination setting. | none |
