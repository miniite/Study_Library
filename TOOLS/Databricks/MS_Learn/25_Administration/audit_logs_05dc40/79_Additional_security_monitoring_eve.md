---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/79_Additional_security_monitoring_eve"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Additional security monitoring events - Antivirus monitoring events

[← Additional security monitoring events - File integrity monitoring events](<78_Additional_security_monitoring_eve.md>) · [Additional security monitoring events - SQL table access events →](<80_Additional_security_monitoring_eve.md>) · section 79/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 79/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

The `response` JSON object in these audit logs always has a `result` field that includes one line of the original scan result. Each scan result is represented typically by multiple audit log records, one for each line of the original scan output. For details of what could appear in this file, see the following [third-party documentation](https://docs.clamav.net/).

The following event is logged at the workspace level.

These events are logged under the `service_name` of `clamAVScanService-dataplane`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `clamAVScanAction` | The antivirus monitoring performs a scan. A log will generate for each line of the original scan output. | - `instanceId` |
