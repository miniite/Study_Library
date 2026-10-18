---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification_tags/14_Regional_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported classification tags - Regional tags

[← Global tags](<13_Global_tags.md>) · [overview ↑](<_index.md>) · section 14/14 of [Supported classification tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/14)** - Reference list of classification tags supported by Databricks Data Classification, organized by global tags, regional tags, and compliance frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Regional tags detect sensitive data specific to certain countries or regions. The following regional tags are supported by Data Classification. With the exception of United States tags, which are available in all regions, regional tags are available in Databricks workspaces deployed in the corresponding region only.

### United States

These tags are available in Databricks workspaces deployed in **all regions**.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.us_bank_number` | US bank account number |  |
| `class.us_driver_license` | US driver license | US state-issued driver license. Use `class.driver_license` for broader coverage across US, UK, DE, AU, BR, IN, CA, JP, and IT. |
| `class.us_itin` | US Individual Taxpayer Identification Number | Tax processing ID for individuals not eligible for a US SSN. |
| `class.us_passport` | US passport | US passport number. Use `class.passport` for broader coverage across US, UK, DE, AU, BR, IN, CA, JP, and IT. |
| `class.us_ssn` | US Social Security Number | Issued by the US Social Security Administration. |

### Australia

These tags are available in Databricks workspaces deployed in AU regions only.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.au_medicare` | Australian Medicare card number | Issued by Services Australia on Medicare cards. |
| `class.au_tfn` | Australian Tax File Number | Issued by the Australian Taxation Office. |

### Brazil

These tags are available in Databricks workspaces deployed in BR regions only.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.br_cnpj` | Brazilian corporate taxpayer ID | Cadastro Nacional da Pessoa Jurídica — tax ID for legal entities in Brazil. |
| `class.br_cns` | Brazilian national health card number | Cartão Nacional de Saúde (CNS) — SUS public health system card number. |
| `class.br_cpf` | Brazilian individual taxpayer ID | Cadastro de Pessoas Físicas — tax ID for individuals in Brazil. |
| `class.br_pis` | Brazilian PIS/PASEP/NIS number | Programa de Integração Social — social identification number for workers in Brazil. |
| `class.br_rg` | Brazilian national ID | Registro Geral — state-issued identity document. |
| `class.br_titulo_eleitor` | Brazilian voter registration number | Título de Eleitor — voter registration number issued by the Brazilian electoral authority. |

### Canada

These tags are available in Databricks workspaces deployed in CA regions only.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.ca_health_number` | Canadian provincial health card number | Issued by a provincial or territorial health plan (for example, Ontario OHIP, Quebec RAMQ, or BC PHN). |
| `class.ca_pr_card` | Canadian Permanent Resident Card number | Issued by Immigration, Refugees and Citizenship Canada (IRCC): two letters followed by 7 or 10 digits. |
| `class.ca_social_insurance_number` | Canadian Social Insurance Number (SIN) | Issued by the Government of Canada for tax and government programs. Known as NAS (numéro d'assurance sociale) in French. |

### Denmark

These country-specific tags are available only in Databricks workspaces deployed in Europe.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.dk_cpr` | Danish personal identification number | CPR-nummer — national identification number. |

### France

These country-specific tags are available only in Databricks workspaces deployed in Europe.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.fr_id_card` | French national ID card number | Carte Nationale d'Identité — national identity card number. |
| `class.fr_nir` | French social security number (NIR) | Numéro de sécurité sociale (NIR) — national insurance number, also known as the INSEE number. |
| `class.fr_tax_id` | French tax identification number (SPI) | Numéro fiscal de référence (SPI) — tax identification number. |

### Germany

These country-specific tags are available only in Databricks workspaces deployed in Europe.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.de_id_card` | German ID card number | Personalausweis — national identity card issued to German citizens. |
| `class.de_svnr` | German social insurance number | Sozialversicherungsnummer — used for German social security. |
| `class.de_tax_id` | German tax ID | Steueridentifikationsnummer — personal tax identifier assigned at birth. |

### India

These tags are available in Databricks workspaces deployed in IN regions only.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.in_aadhaar` | Indian Aadhaar number | Unique identification number issued by the Unique Identification Authority of India (UIDAI). Also known as UID. |
| `class.in_esic` | Indian Employee State Insurance number | Employee State Insurance (ESI/ESIC) Insured Person number. |
| `class.in_pan` | Indian Permanent Account Number (PAN) | Tax identifier issued by the Indian Income Tax Department. |
| `class.in_uan` | Indian Universal Account Number (UAN) | EPFO Universal Account Number linking provident fund and pension accounts. |
| `class.in_voter_id` | Indian Voter ID (EPIC) | Voter identification issued by the Election Commission of India. |

### Israel

These country-specific tags are available only in Databricks workspaces deployed in Europe.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.il_teudat_zehut` | Israeli national ID number | Teudat Zehut — national identity number. |

### Italy

These country-specific tags are available only in Databricks workspaces deployed in Europe.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.it_codice_fiscale` | Italian fiscal code | Codice Fiscale — Italian tax and identity code. Also used for the Tessera Sanitaria health card. |
| `class.it_id_card` | Italian ID card number | Carta d'Identità Elettronica (CIE) — electronic identity card number. |
| `class.it_partita_iva` | Italian VAT number | Partita IVA — Italian value-added tax number. |

### Japan

These tags are available in Databricks workspaces deployed in JP regions only.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.jp_my_number` | Japanese Individual Number (My Number) | Japan's national identification and tax number (マイナンバー). |
| `class.jp_pension_number` | Japanese Basic Pension Number | Basic Pension Number (基礎年金番号) — national pension identifier issued in Japan. |

### Mexico

These tags are available in Databricks workspaces deployed in MX regions only.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.mx_curp` | Mexican CURP | Clave Única de Registro de Población — population registry identifier. |
| `class.mx_nss` | Mexican Social Security Number (NSS) | IMSS Número de Seguridad Social — social security identifier. |
| `class.mx_rfc` | Mexican RFC taxpayer ID | Registro Federal de Contribuyentes — taxpayer identifier. |
| `class.mx_voter_id` | Mexican voter ID | INE Clave de Elector — electoral registry identifier. |

### Netherlands

These country-specific tags are available only in Databricks workspaces deployed in Europe.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.nl_bsn` | Dutch citizen service number (BSN) | Burgerservicenummer — national identification number. |

### Norway

These country-specific tags are available only in Databricks workspaces deployed in Europe.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.no_d_number` | Norwegian D-number | Temporary identification number for non-residents. |
| `class.no_fodselsnummer` | Norwegian national identity number | Fødselsnummer — national identification number. |

### Spain

These country-specific tags are available only in Databricks workspaces deployed in Europe.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.es_business_tax_id` | Spanish business tax ID | Tax identifier for a legal entity, formerly known as CIF. |
| `class.es_dni` | Spanish national identity number | Documento Nacional de Identidad (DNI) — national identity number. |
| `class.es_nie` | Spanish foreigner identity number | Número de Identidad de Extranjero (NIE) — foreigner identity number. |

### Sweden

These country-specific tags are available only in Databricks workspaces deployed in Europe.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.se_personnummer` | Swedish personal identity number | Personnummer — national identification number. |

### Switzerland

These country-specific tags are available only in Databricks workspaces deployed in Europe.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.ch_ahv` | Swiss social security number | AHV or AVS — national social security number. |

### United Arab Emirates

These tags are available in Databricks workspaces deployed in UAE regions only.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.ae_emirates_id` | UAE Emirates ID | Emirates ID — national identity number. |

### United Kingdom

These country-specific tags are available only in Databricks workspaces deployed in Europe.

| Regional tag | Description | Note |
| --- | --- | --- |
| `class.uk_nhs` | UK National Health Service (NHS) number | Assigned to patients registered with the NHS. |
| `class.uk_nino` | UK National Insurance Number | Used in the UK for social security and tax purposes. |
| `class.uk_sort_code` | UK bank sort code | Six-digit code identifying a bank and branch. |
| `class.uk_utr` | UK Unique Taxpayer Reference | Tax identifier issued by HM Revenue and Customs (HMRC) for self-assessment. |
