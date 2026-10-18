---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/microsoft_365/03_Connector_and_Lakewatch_schemas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Microsoft 365 audit logs - Connector and Lakewatch schemas

[← Configure Microsoft 365 for ingestion](<02_Configure_Microsoft_365_for_ingest.md>) · [Connector and Lakewatch schemas - Lakewatch-managed columns →](<04_Connector_and_Lakewatch_schemas_La.md>) · section 3/7 of [Microsoft 365 audit logs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Lakewatch provides an API connector to ingest audit logs from Microsoft 365.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Microsoft 365 Audit Logs connector supports five source tables in the `default` source schema. Microsoft can add fields and event types to these payloads. For field definitions, see the [Microsoft 365 Management Activity API schema](https://learn.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-schema).

| Source table | Microsoft content type | Built-in Lakewatch parser |
| --- | --- | --- |
| `audit_azure_active_directory` | `Audit.AzureActiveDirectory` | `microsoft365_audit_azure_active_directory` |
| `audit_exchange` | `Audit.Exchange` | `microsoft365_audit_exchange` |
| `audit_sharepoint` | `Audit.SharePoint` | `microsoft365_audit_sharepoint` |
| `audit_general` | `Audit.General` | `microsoft365_audit_general` |
| `dlp_all` | `DLP.All` | `microsoft365_dlp_all` |

The connector writes each selected source table to the datasource's raw destination. Each source table has a registered built-in parser that writes a separate parsed table named after the parser, unless you set a parsed destination when you configure the datasource.
