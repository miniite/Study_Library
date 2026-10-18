---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/microsoft_365/07_Frequently_asked_questions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Microsoft 365 audit logs - Frequently asked questions

[← Connector and Lakewatch schemas - Parser observables](<06_Connector_and_Lakewatch_schemas_Pa.md>) · [overview ↑](<_index.md>) · section 7/7 of [Microsoft 365 audit logs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Lakewatch provides an API connector to ingest audit logs from Microsoft 365.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**I am unable to find my subscription plan to be used while making UC connection**

If the subscription plan isn't available, use a tenant ID lookup website like <https://tenantidlookup.com/> and enter your tenant ID. Look at the **Tenant Region Sub Scope** field. If it's empty, you're on the Enterprise plan; otherwise, it shows the plan.

---

## Troubleshooting

**I'm not able to see any records ingested in the first sync**

According to Microsoft 365 Management API documentation, it can take up to 12 hours for the first content blobs to become available after a subscription is created. Therefore, if the subscription was not previously enabled, there may be a delay of up to 12 hours before audit log data becomes available for ingestion.
