---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/opensharing/07_Delta_Lake_feature_support_matrix"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is OpenSharing? - Delta Lake feature support matrix

[← OpenSharing and streaming](<06_OpenSharing_and_streaming.md>) · [OpenSharing FAQs →](<08_OpenSharing_FAQs.md>) · section 7/9 of [What is OpenSharing?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - OpenSharing is Databricks' open protocol for securely sharing data and AI assets with users outside your organization, whether or not they use Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/](https://learn.microsoft.com/en-us/azure/databricks/opensharing/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

OpenSharing supports most Delta Lake features when you share a table. This support matrix lists:

- Delta features that require specific versions of Databricks Runtime, the open-source OpenSharing Spark connector, or the open-source OpenSharing Python connector.
- Partially supported features.

| Feature | Provider | Databricks recipient | Open source recipient |
| --- | --- | --- | --- |
| Deletion vectors | Tables must be shared with history. | - Databricks Runtime 14.1+ for batch queries - Databricks Runtime 14.2+ for CDF and streaming queries | - OpenSharing Spark connector 3.1+ - OpenSharing Python connector 1.1.0+ - Power BI v2.132.908.0+ |
| Column mapping | Tables must be shared with history. | - Databricks Runtime 14.1+ for batch queries - Databricks Runtime 14.2+ for CDF and streaming queries | - OpenSharing Spark connector 3.1+ - Supported with [limitations](<../read_data_open/_index.md>) in OpenSharing Python connector - Power BI v2.132.908.0+ |
| Delta with Iceberg reads | Tables must be shared with history. | - Databricks Runtime 14.1+ for batch queries - Databricks Runtime 14.2+ for CDF and streaming queries | - OpenSharing Spark connector 3.1+ - OpenSharing Python connector 1.1.0+ - Power BI v2.132.908.0+ |
| V2 checkpoint | Supported with [limitations](#limits) | Supported with [limitations](#limits) | Supported with [limitations](#limits) |
| TimestampNTZ | Supported | Databricks Runtime 14.1+ | OpenSharing Spark connector 3.3+ |
| Liquid clustering | Supported with [limitations](#limits) | Supported with [limitations](#limits) | Supported with [limitations](#limits) |
