---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/microsoft_365/01_Prerequisites_Known_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Microsoft 365 audit logs - Prerequisites + Known limitations

[← overview](<_index.md>) · [Configure Microsoft 365 for ingestion →](<02_Configure_Microsoft_365_for_ingest.md>) · section 1/7 of [Microsoft 365 audit logs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Lakewatch provides an API connector to ingest audit logs from Microsoft 365.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

The connector requires:

1. Serverless [Lakeflow Spark Declarative Pipelines](https://docs.databricks.com/en/dlt/index.html) turned on in your workspace.
2. Unity Catalog, with privileges to create or use a Unity Catalog connection. See [Connection permissions](<../api_connectors.md#connection-permissions>).
3. [Office 365 unified auditing](https://learn.microsoft.com/en-us/purview/audit-log-enable-disable) enabled for your organization.
4. Permission to register an application in Microsoft Entra ID.
5. Permission to grant tenant-wide admin consent for Office 365 Management APIs.

- SCD type 2 is not supported, since Microsoft 365 Audit Logs are append-only.
- As per the Microsoft 365 Management API documentation, audit logs can be retrieved only after a **subscription** to fetch the content blobs has been created and activated. The connector attempts to create and activate the subscription at the start of ingestion. Therefore, if a subscription was not already enabled, the connector ingests only those audit records generated after the subscription becomes active. We also recommend **not disabling the subscription** midway to avoid any potential data loss.
- The Microsoft 365 Management API provides access to audit logs only for the **most recent seven days** from the creation of subscription. Hence if the interval between two consecutive pipeline executions exceeds seven days, the connector ingests only the logs corresponding to past week. To ensure no data loss, schedule the pipeline to run at intervals much shorter than 7 days.
- Historical lookback can't exceed the 7 days Microsoft 365 retains audit logs. See [Choose how far back to ingest](<../api_connectors.md#choose-how-far-back-to-ingest>).
