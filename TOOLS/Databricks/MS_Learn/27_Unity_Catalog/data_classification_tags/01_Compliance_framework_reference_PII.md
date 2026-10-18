---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification_tags/01_Compliance_framework_reference_PII"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported classification tags - Compliance framework reference - PII

[← overview](<_index.md>) · [Compliance framework reference - PCI DSS →](<02_Compliance_framework_reference_PCI.md>) · section 1/14 of [Supported classification tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/14)** - Reference list of classification tags supported by Databricks Data Classification, organized by global tags, regional tags, and compliance frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These tags detect personally identifiable information (PII) — data that can be used to identify an individual, either directly or in combination with other data.

**Global tags for this framework**

| Tag | Description |
| --- | --- |
| `class.bank_number` | Bank account number |
| `class.credit_card` | Credit card number |
| `class.date_of_birth` | Date of birth |
| `class.driver_license` | Driver license |
| `class.email_address` | Email address |
| `class.location` | Location |
| `class.name` | Name |
| `class.passport` | Passport |
| `class.phone_number` | Phone number |

**Regional tags for this framework**

| Tag | Description |
| --- | --- |
| `class.ae_emirates_id` | UAE Emirates ID |
| `class.au_medicare` | Australian Medicare card number |
| `class.au_tfn` | Australian Tax File Number |
| `class.br_cns` | Brazilian national health card number |
| `class.br_cpf` | Brazilian individual taxpayer ID |
| `class.br_pis` | Brazilian PIS/PASEP/NIS number |
| `class.br_rg` | Brazilian national ID |
| `class.br_titulo_eleitor` | Brazilian voter registration number |
| `class.ca_health_number` | Canadian provincial health card number |
| `class.ca_pr_card` | Canadian Permanent Resident Card number |
| `class.ca_social_insurance_number` | Canadian Social Insurance Number |
| `class.ch_ahv` | Swiss social security number |
| `class.de_id_card` | German ID card number |
| `class.de_svnr` | German social insurance number |
| `class.de_tax_id` | German tax ID |
| `class.dk_cpr` | Danish personal identification number |
| `class.es_dni` | Spanish national identity number |
| `class.es_nie` | Spanish foreigner identity number |
| `class.fr_id_card` | French national ID card number |
| `class.fr_nir` | French social security number |
| `class.fr_tax_id` | French tax identification number |
| `class.il_teudat_zehut` | Israeli national ID number |
| `class.in_aadhaar` | Indian Aadhaar number |
| `class.in_esic` | Indian Employee State Insurance number |
| `class.in_pan` | Indian Permanent Account Number |
| `class.in_uan` | Indian Universal Account Number |
| `class.in_voter_id` | Indian Voter ID |
| `class.it_codice_fiscale` | Italian fiscal code |
| `class.it_id_card` | Italian ID card number |
| `class.jp_my_number` | Japanese Individual Number |
| `class.jp_pension_number` | Japanese Basic Pension Number |
| `class.mx_curp` | Mexican CURP |
| `class.mx_nss` | Mexican Social Security Number |
| `class.mx_rfc` | Mexican RFC taxpayer ID |
| `class.mx_voter_id` | Mexican voter ID |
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
