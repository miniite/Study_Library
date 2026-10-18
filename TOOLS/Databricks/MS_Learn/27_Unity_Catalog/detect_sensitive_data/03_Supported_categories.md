---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/detect_sensitive_data/03_Supported_categories"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detect sensitive data with a service policy - Supported categories

[← How the policy works](<02_How_the_policy_works.md>) · [Detection accuracy →](<04_Detection_accuracy.md>) · section 3/5 of [Detect sensitive data with a service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Detect sensitive data on AI model services and MCP services with the built-in Sensitive Data Detection service policy in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Sensitive Data Detection detects the following 15 categories, grouped by jurisdiction. In the **Classification tags** field, select the tags you want to detect. Each is listed in the **Tag** column below, for example, `class.us_ssn`. See [Data Classification system tags](<../data_classification_tags/_index.md>) for accepted tag values.

The **Detection method** column shows how Azure Databricks identifies each category:

- Regex: a pattern match on the value's format.
- Checksum: a validation check on the matched value, such as the Luhn check on a card number, that rejects values that fit the format but can't be valid.
- Context keywords: a related word must appear near the match, for example "SSN" near a nine-digit number. Because a bare number is ambiguous, these categories require a nearby keyword to *block*, though redaction still fires on the format alone.

### Global identifiers

| Tag | Detects | Detection method |
| --- | --- | --- |
| `class.email_address` | Email address | Regex |
| `class.ip_address` | IP address | Regex |
| `class.mac_address` | MAC address | Regex |
| `class.vin` | Vehicle Identification Number | Regex + check digit + context keywords |
| `class.credit_card` | Credit card number | Regex + Luhn checksum |
| `class.iban_code` | International Bank Account Number | Regex + ISO 7064 checksum |
| `class.phone_number` | Phone number | Regex + context keywords |

### United States

| Tag | Detects | Detection method |
| --- | --- | --- |
| `class.us_ssn` | US Social Security Number | Regex + context keywords |
| `class.us_itin` | US Individual Taxpayer Identification Number | Regex + context keywords |
| `class.us_passport` | US passport | Regex + context keywords |
| `class.us_bank_number` | US bank account number | Regex + context keywords |

### United Kingdom

| Tag | Detects | Detection method |
| --- | --- | --- |
| `class.uk_nhs` | UK NHS number | Regex + mod-11 checksum + context keywords |
| `class.uk_nino` | UK National Insurance Number | Regex |

### India

| Tag | Detects | Detection method |
| --- | --- | --- |
| `class.in_pan` | Indian Permanent Account Number | Regex |
| `class.in_aadhaar` | Indian Aadhaar number | Regex + Verhoeff checksum + context keywords |

### What isn't detected

Sensitive Data Detection covers structured data that a pattern can match reliably. It doesn't detect:

- **Names, locations, and organizations**, and other free-text entities that need language understanding to identify. Detecting these reliably requires a model, not a pattern. To cover this content, see [Block other sensitive data with an LLM judge](#block-other-sensitive-data-with-an-llm-judge).
- **Identifiers that are only a run of digits with no checksum or standard format**, such as some national IDs and device identifiers. Matching these on shape alone would flag too much ordinary text.
