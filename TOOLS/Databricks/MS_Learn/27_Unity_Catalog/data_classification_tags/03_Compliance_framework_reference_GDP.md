---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification_tags/03_Compliance_framework_reference_GDP"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported classification tags - Compliance framework reference - GDPR

[← Compliance framework reference - PCI DSS](<02_Compliance_framework_reference_PCI.md>) · [Compliance framework reference - HIPAA →](<04_Compliance_framework_reference_HIP.md>) · section 3/14 of [Supported classification tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/14)** - Reference list of classification tags supported by Databricks Data Classification, organized by global tags, regional tags, and compliance frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These tags detect personal data as defined under the General Data Protection Regulation (GDPR).

**Global tags for this framework**

| Tag | Description |
| --- | --- |
| `class.age` | Age |
| `class.bank_number` | Bank account number |
| `class.biometric_data` | Biometric data |
| `class.card_track_data` | Card track data |
| `class.credit_card` | Credit card number |
| `class.criminal_background` | Criminal background |
| `class.date_of_birth` | Date of birth |
| `class.driver_license` | Driver license |
| `class.email_address` | Email address |
| `class.ethnicity` | Ethnicity |
| `class.genetic_data` | Genetic data |
| `class.health_data` | Health data |
| `class.health_plan_beneficiary_number` | Health plan beneficiary number |
| `class.iban_code` | International Bank Account Number |
| `class.imei` | International Mobile Equipment Identity |
| `class.ip_address` | IP address |
| `class.license_plate` | License plate |
| `class.location` | Location |
| `class.mac_address` | MAC address |
| `class.marital_status` | Marital status |
| `class.medical_record_number` | Medical record number |
| `class.name` | Name |
| `class.passport` | Passport |
| `class.phone_number` | Phone number |
| `class.political_opinion` | Political opinion |
| `class.religious_belief` | Religious belief |
| `class.sexual_data` | Sexual data |
| `class.sexual_orientation` | Sexual orientation |
| `class.trade_union_membership` | Trade union membership |
| `class.vin` | Vehicle Identification Number |

**Regional tags for this framework**

| Tag | Description |
| --- | --- |
| `class.de_id_card` | German ID card number |
| `class.de_svnr` | German social insurance number |
| `class.de_tax_id` | German tax ID |
| `class.dk_cpr` | Danish personal identification number |
| `class.es_dni` | Spanish national identity number |
| `class.es_nie` | Spanish foreigner identity number |
| `class.fr_id_card` | French national ID card number |
| `class.fr_nir` | French social security number |
| `class.fr_tax_id` | French tax identification number |
| `class.it_codice_fiscale` | Italian fiscal code |
| `class.it_id_card` | Italian ID card number |
| `class.nl_bsn` | Dutch citizen service number |
| `class.no_d_number` | Norwegian D-number |
| `class.no_fodselsnummer` | Norwegian national identity number |
| `class.se_personnummer` | Swedish personal identity number |
| `class.uk_nhs` | UK NHS number |
| `class.uk_nino` | UK National Insurance Number |
| `class.uk_utr` | UK Unique Taxpayer Reference |
| `class.us_driver_license` | US driver license |
| `class.us_itin` | US Individual Taxpayer Identification Number |
| `class.us_passport` | US passport |
| `class.us_ssn` | US Social Security Number |
