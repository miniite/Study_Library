---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/multi_domain/07_Step_7_Verify_the_results"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Implement multi-domain column masking with sensitivity tiers - Step 7: Verify the results

[← Step 6: Create the domain column mask policies](<06_Step_6_Create_the_domain_column_ma.md>) · [Why this pattern works →](<08_Why_this_pattern_works.md>) · section 7/9 of [Implement multi-domain column masking with sensitivity tiers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Tutorial: implement domain-aware column masking with sensitivity tiers and region-based row filtering using AND conditions in ABAC MATCH COLUMNS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

All eight policies (two row filters and six column masks) are now active. Run the following query and verify that the results match what your group membership permits.

```sql
SELECT * FROM abac_tutorial.domain_demo.employee_records;
```

**HR team member in US region** (`hr_team` + `us_team`):

| id | employee\_name | ssn | email | customer\_list | cost\_center | salary\_band | emp\_region | department |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Alice Johnson | 123-45-6789 | `a***` | \*\*\*REDACTED\*\*\* | `C***` | \*\*\*REDACTED\*\*\* | us | Engineering |
| 2 | Bob Smith | 234-56-7890 | `b***` | \*\*\*REDACTED\*\*\* | `C***` | \*\*\*REDACTED\*\*\* | us | Sales |
| 5 | Eva Martinez | 567-89-0123 | `e***` | \*\*\*REDACTED\*\*\* | `C***` | \*\*\*REDACTED\*\*\* | us | HR |

HR columns (`employee_name`, `ssn`) are unmasked. Marketing internal (`email`) is partially masked and confidential (`customer_list`) is redacted. Finance internal (`cost_center`) is partially masked and confidential (`salary_band`) is redacted.

**Finance team member in EU region** (`finance_team` + `eu_team`):

| id | employee\_name | ssn | email | customer\_list | cost\_center | salary\_band | emp\_region | department |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 3 | `C***` | \*\*\*REDACTED\*\*\* | `c***` | \*\*\*REDACTED\*\*\* | CC-5010 | Band 8 | eu | Engineering |
| 4 | `D***` | \*\*\*REDACTED\*\*\* | `d***` | \*\*\*REDACTED\*\*\* | CC-2010 | Band 4 | eu | Marketing |

Finance columns (`cost_center`, `salary_band`) are unmasked. All other domain columns are masked or redacted.

**User in `hr_team` + `marketing_team` + `us_team`:**

| id | employee\_name | ssn | email | customer\_list | cost\_center | salary\_band | emp\_region | department |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Alice Johnson | 123-45-6789 | [alice@acme.com](mailto:alice@acme.com) | Tier-1 Enterprise | `C***` | \*\*\*REDACTED\*\*\* | us | Engineering |

Both HR and Marketing columns are unmasked because the user belongs to both groups. Finance columns remain masked.
