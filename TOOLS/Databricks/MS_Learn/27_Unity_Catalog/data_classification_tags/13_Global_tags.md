---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification_tags/13_Global_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported classification tags - Global tags

[← Compliance framework reference - UAE PDPL](<12_Compliance_framework_reference_UAE.md>) · [Regional tags →](<14_Regional_tags.md>) · section 13/14 of [Supported classification tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/14)** - Reference list of classification tags supported by Databricks Data Classification, organized by global tags, regional tags, and compliance frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Global tags detect sensitive data regardless of geographic origin. The following global tags are supported by Data Classification.

| Global tag | Description | Note |
| --- | --- | --- |
| `class.age` | Age |  |
| `class.bank_number` | Bank account number | Detects bank account and routing or branch numbers issued in the US, UK, AU, BR, IN, CA, JP, and MX. Use `class.us_bank_number` for US-specific detection. |
| `class.biometric_data` | Biometric data | Biometric identifiers such as fingerprints, facial scans, iris or retina scans, or voiceprints. |
| `class.card_expiration_date` | Card expiration date | Payment card expiration date. |
| `class.card_pin` | Card PIN | Payment card personal identification number or encrypted PIN block. |
| `class.card_security_code` | Card security code | Card verification value, including CVV2, CVC2, CID, and CAV2. |
| `class.card_track_data` | Card track data | Full magnetic-stripe track data from a payment card. |
| `class.compensation` | Compensation | Employee compensation information. |
| `class.credit_card` | Credit card number |  |
| `class.credit_score` | Credit score | Credit score from a credit bureau or lending model. |
| `class.criminal_background` | Criminal background | Criminal convictions or background-check results. |
| `class.date_of_birth` | Date of birth |  |
| `class.driver_license` | Driver license | Detects driver licenses issued in the US, UK, DE, AU, BR, IN, CA, JP, and IT. |
| `class.email_address` | Email address |  |
| `class.employment_status` | Employment status | Employment status or type for an employee. |
| `class.ethnicity` | Ethnicity | Racial or ethnic origin. |
| `class.genetic_data` | Genetic data | Genetic data, including DNA or RNA sequences, genotype, or genetic markers. |
| `class.health_data` | Health data | Health or medical information about an individual, including diagnoses, conditions, treatments, or medications. |
| `class.health_plan_beneficiary_number` | Health plan beneficiary number | Health insurance member or subscriber identifier, including the US Medicare Beneficiary Identifier (MBI), Medicaid IDs, and commercial insurer member IDs. |
| `class.iban_code` | International Bank Account Number |  |
| `class.imei` | International Mobile Equipment Identity | 15-digit identifier for a mobile device. |
| `class.ip_address` | IP address | Detects both IPv4 and IPv6 addresses. |
| `class.license_plate` | License plate | Detects license plates issued in the US, UK, DE, AU, BR, IN, CA, JP, and IT. |
| `class.location` | Location | Includes cities, states, countries or regions, and other geographic references. |
| `class.mac_address` | MAC address | Media Access Control hardware identifier for a network interface. |
| `class.marital_status` | Marital status |  |
| `class.medical_date` | Medical date | Clinical date related to an individual, such as an admission date, discharge date, or date of death. |
| `class.medical_device_id` | Medical device identifier | FDA Unique Device Identifiers (UDI) and their GS1, HIBCC, or ICCBBA components, plus device-specific serial or lot numbers. Scoped to medical devices only. |
| `class.medical_license` | Medical license | Medical provider credential identifier, such as a US National Provider Identifier (NPI) or a state-issued medical license number. |
| `class.medical_record_number` | Medical record number | Provider-assigned internal identifier for a patient's medical record within a hospital or health system. |
| `class.name` | Name of a person |  |
| `class.passport` | Passport | Detects passports issued in the US, UK, DE, AU, BR, IN, CA, JP, and IT. |
| `class.phone_number` | Phone number |  |
| `class.political_opinion` | Political opinion | Political opinions or affiliations, including party membership, political views, or ideology. |
| `class.religious_belief` | Religious belief | Religious or philosophical beliefs, including religion, denomination, faith, or creed. |
| `class.secret` | Software security secret | Software security credential or secret. |
| `class.sexual_data` | Sexual data | Information about an individual's sex life or sexual activity, distinct from sexual orientation. |
| `class.sexual_orientation` | Sexual orientation |  |
| `class.swift_code` | SWIFT code | SWIFT or Business Identifier Code (BIC) used for international wire transfers. |
| `class.trade_union_membership` | Trade union membership | Trade union or labor union membership. |
| `class.url` | URL |  |
| `class.vin` | Vehicle Identification Number | Standard VIN format used across most countries or regions. |
