---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification_tags/06_Compliance_framework_reference_FCR"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported classification tags - Compliance framework reference - FCRA

[← Compliance framework reference - GLBA](<05_Compliance_framework_reference_GLB.md>) · [Compliance framework reference - India DPDPA →](<07_Compliance_framework_reference_Ind.md>) · section 6/14 of [Supported classification tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/14)** - Reference list of classification tags supported by Databricks Data Classification, organized by global tags, regional tags, and compliance frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These tags detect consumer credit information regulated under the Fair Credit Reporting Act (FCRA).

**Global tags for this framework**

| Tag | Description |
| --- | --- |
| `class.compensation` | Compensation |
| `class.credit_card` | Credit card number |
| `class.credit_score` | Credit score |
| `class.criminal_background` | Criminal background |
| `class.date_of_birth` | Date of birth |
| `class.employment_status` | Employment status |
| `class.location` | Location |
| `class.name` | Name |
| `class.phone_number` | Phone number |

**Regional tags for this framework**

| Tag | Description |
| --- | --- |
| `class.us_itin` | US Individual Taxpayer Identification Number |
| `class.us_ssn` | US Social Security Number |
