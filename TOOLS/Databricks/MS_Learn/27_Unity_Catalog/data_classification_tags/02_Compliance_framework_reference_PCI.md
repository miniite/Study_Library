---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification_tags/02_Compliance_framework_reference_PCI"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported classification tags - Compliance framework reference - PCI DSS

[← Compliance framework reference - PII](<01_Compliance_framework_reference_PII.md>) · [Compliance framework reference - GDPR →](<03_Compliance_framework_reference_GDP.md>) · section 2/14 of [Supported classification tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/14)** - Reference list of classification tags supported by Databricks Data Classification, organized by global tags, regional tags, and compliance frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These tags detect payment card data regulated under the Payment Card Industry Data Security Standard (PCI DSS).

**Global tags for this framework**

| Tag | Description |
| --- | --- |
| `class.card_expiration_date` | Card expiration date |
| `class.card_pin` | Card PIN |
| `class.card_security_code` | Card security code |
| `class.card_track_data` | Card track data |
| `class.credit_card` | Credit card number |
