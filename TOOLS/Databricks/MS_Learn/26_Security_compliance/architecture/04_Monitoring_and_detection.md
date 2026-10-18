---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/architecture/04_Monitoring_and_detection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data exfiltration protection architecture - Monitoring and detection

[← Workspace restrictions](<03_Workspace_restrictions.md>) · [Azure architecture →](<05_Azure_architecture.md>) · section 4/5 of [Data exfiltration protection architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - End-to-end AWS and Azure reference architectures that implement network-level data exfiltration protection for Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture](https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Preventive controls reduce the risk of data exfiltration, but monitoring detects when controls fail or when attackers bypass them.

![Alerts icon.](<../../_media/notificationicon_ca98a4_da821d.svg>) **System tables for audit monitoring**

Use Azure Databricks [Monitor costs using system tables](<../../25_Administration/system_tables_c4c93c/_index.md>) to monitor data access patterns. The [Audit log system table reference](<../../25_Administration/audit_logs.md>) captures workspace events including:

- User authentication and access attempts.
- Data read and write operations.
- Administrative configuration changes.
- Credential usage and external location access.

Set up alerts for suspicious activity, such as unusual data volumes, access from unexpected locations, or attempts to access unauthorized resources.

![Cloud icon.](<../../_media/cloudicon_a54a8c_0b964b.svg>) **Cloud-native log integration**

Ingest cloud-specific logs to supplement Azure Databricks system tables:

- Configure Azure Monitor and Activity Log to capture storage access events, managed identity usage, and network flow logs.

Correlate cloud-native logs with Azure Databricks audit logs for complete visibility into data movement across your environment.
