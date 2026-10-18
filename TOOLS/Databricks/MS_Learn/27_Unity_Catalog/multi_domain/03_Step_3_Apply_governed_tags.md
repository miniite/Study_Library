---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/multi_domain/03_Step_3_Apply_governed_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Implement multi-domain column masking with sensitivity tiers - Step 3: Apply governed tags

[← Step 2: Build sample data](<02_Step_2_Build_sample_data.md>) · [Step 4: Create the UDFs →](<04_Step_4_Create_the_UDFs.md>) · section 3/9 of [Implement multi-domain column masking with sensitivity tiers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Tutorial: implement domain-aware column masking with sensitivity tiers and region-based row filtering using AND conditions in ABAC MATCH COLUMNS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tag each sensitive column with both its `domain` and `sensitivity` values. These two tags together allow each policy to target a specific domain and sensitivity combination using AND conditions in `MATCH COLUMNS`. The `emp_region` column gets a key-only `region` tag because the policy only needs to identify the column rather than check a specific value.

```sql
-- HR domain
ALTER TABLE employee_records
  ALTER COLUMN employee_name SET TAGS ('domain' = 'hr', 'sensitivity' = 'internal');
ALTER TABLE employee_records
  ALTER COLUMN ssn SET TAGS ('domain' = 'hr', 'sensitivity' = 'confidential');

-- Marketing domain
ALTER TABLE employee_records
  ALTER COLUMN email SET TAGS ('domain' = 'marketing', 'sensitivity' = 'internal');
ALTER TABLE employee_records
  ALTER COLUMN customer_list SET TAGS ('domain' = 'marketing', 'sensitivity' = 'confidential');

-- Finance domain
ALTER TABLE employee_records
  ALTER COLUMN cost_center SET TAGS ('domain' = 'finance', 'sensitivity' = 'internal');
ALTER TABLE employee_records
  ALTER COLUMN salary_band SET TAGS ('domain' = 'finance', 'sensitivity' = 'confidential');

-- Region tag for row filtering
ALTER TABLE employee_records
  ALTER COLUMN emp_region SET TAGS ('region' = '');
```
