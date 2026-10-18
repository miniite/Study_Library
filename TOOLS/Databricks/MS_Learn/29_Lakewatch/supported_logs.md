---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/supported_logs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported logs

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/)

<!-- explainer:start -->
> **From Microsoft Learn** - Browse the log sources Lakewatch supports and how each one is ingested: API connectors and cloud storage sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

Lakewatch ingests security logs from the following sources. Each source is ingested through an **API connector** or from **cloud storage** with Auto Loader, and is schematized by a built-in parser. Select a source for its onboarding steps, the parsed schema, and the observables Lakewatch extracts.

| Source | Data | Ingestion |
| --- | --- | --- |
| [1Password](<1password.md>) | Audit events, item usages, sign-in attempts | API connectors |
| [Akamai WAF](<akamai_waf.md>) | Web application firewall (WAF) security logs | API connectors |
| [Atlassian](<atlassian.md>) | Organization audit logs | API connectors |
| [AWS CloudTrail](<aws_cloudtrail.md>) | Account activity and API usage | Cloud storage |
| [AWS GuardDuty](<aws_guardduty.md>) | Threat detection findings | Cloud storage |
| [Azure audit logs](<azure_audit.md>) | Microsoft Entra ID (Azure AD) audit logs | Cloud storage |
| [Azure Monitor activity logs](<azure_monitor_activity.md>) | Subscription-level resource activity | Cloud storage |
| [Cloudflare audit logs](<cloudflare.md>) | Account and zone configuration changes | Cloud storage |
| [CrowdStrike](<crowdstrike.md>) | Falcon Event Streams logs | API connectors |
| [GitHub](<github.md>) | Organization audit logs | API connectors |
| [Google Cloud audit logs](<gcp_audit_logs.md>) | Admin activity, data access, and system events | Cloud storage |
| [Google Workspace](<google_workspace/_index.md>) | Application and service audit activity | API connectors |
| [Microsoft 365](<microsoft_365/_index.md>) | Audit logs (Azure AD, Exchange, SharePoint, Data Loss Prevention) | API connectors |
| [Okta](<okta.md>) | System logs | API connectors |
| [Wiz](<wiz.md>) | Audit logs, issues, vulnerability findings | API connectors |
| [Workday](<workday.md>) | Activity logging | API connectors |
