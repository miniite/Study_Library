---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/schedule_subscribe/05_Data_security_for_PDF_attachments"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/schedule-subscribe"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage scheduled dashboard updates and subscriptions - Data security for PDF attachments

[← Dashboard size limits for subscriptions](<04_Dashboard_size_limits_for_subscrip.md>) · [overview ↑](<_index.md>) · section 5/5 of [Manage scheduled dashboard updates and subscriptions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to manage scheduled dashboard updates and subscriptions for published AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/schedule-subscribe](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/schedule-subscribe); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a dashboard PDF is generated for scheduled delivery or download, it is temporarily stored in the cloud storage configured by a workspace admin during workspace creation. This storage is managed by Azure Databricks and is not directly accessible externally. Knowing where PDFs reside and how they are deleted can help you address security and compliance requirements. See [Deploy a workspace using the Azure Portal](<../../25_Administration/create_workspace.md>).

### PDF deletion policy

**Scheduled updates (email subscriptions):** After the email process completes, the PDF is immediately deleted from object storage.

**User-initiated downloads:** When a user manually downloads a dashboard PDF from the UI, the file temporarily remains in object storage for up to 60 days. This retention period allows time for download completion, troubleshooting, or re-downloads if needed.
