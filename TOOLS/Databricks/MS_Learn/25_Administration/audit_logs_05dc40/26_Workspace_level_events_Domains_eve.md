---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/26_Workspace_level_events_Domains_eve"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Domains events

[← Workspace-level events - Request for access events](<25_Workspace_level_events_Request_for.md>) · [Workspace-level events - Discover Page events →](<27_Workspace_level_events_Discover_Pa.md>) · section 26/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 26/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [Domains](<../../27_Unity_Catalog/domains/01_What_are_domains_What_are_subdomai.md#what-are-domains>).

These events are logged under the `service_name` of `domains`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createDomain` | User creates a domain. | - `domain_id` - `draft` - `icon` - `tag_key` |
| `updateDomain` | User updates a domain. | - `domain_id` - `draft` - `icon` |
| `deleteDomain` | User deletes a domain. | - `domain_id` |
| `listDomains` | User lists available domains. |  |
