---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/multi_domain/09_Clean_up"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Implement multi-domain column masking with sensitivity tiers - Clean up

[← Why this pattern works](<08_Why_this_pattern_works.md>) · [overview ↑](<_index.md>) · section 9/9 of [Implement multi-domain column masking with sensitivity tiers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Tutorial: implement domain-aware column masking with sensitivity tiers and region-based row filtering using AND conditions in ABAC MATCH COLUMNS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To remove all objects created in this tutorial, run the following.

```sql
DROP POLICY region_filter_us ON SCHEMA abac_tutorial.domain_demo;
DROP POLICY region_filter_eu ON SCHEMA abac_tutorial.domain_demo;
DROP POLICY mask_internal_hr ON SCHEMA abac_tutorial.domain_demo;
DROP POLICY mask_internal_finance ON SCHEMA abac_tutorial.domain_demo;
DROP POLICY mask_internal_marketing ON SCHEMA abac_tutorial.domain_demo;
DROP POLICY mask_confidential_hr ON SCHEMA abac_tutorial.domain_demo;
DROP POLICY mask_confidential_finance ON SCHEMA abac_tutorial.domain_demo;
DROP POLICY mask_confidential_marketing ON SCHEMA abac_tutorial.domain_demo;
DROP FUNCTION IF EXISTS abac_tutorial.domain_demo.region_filter;
DROP FUNCTION IF EXISTS abac_tutorial.domain_demo.partial_mask;
DROP FUNCTION IF EXISTS abac_tutorial.domain_demo.redact;
DROP TABLE IF EXISTS abac_tutorial.domain_demo.employee_records;
DROP SCHEMA IF EXISTS abac_tutorial.domain_demo CASCADE;
```

To remove the `region`, `domain`, and `sensitivity` governed tags, and the account groups (`hr_team`, `finance_team`, `marketing_team`, `us_team`, `eu_team`), use the Catalog Explorer UI and workspace settings respectively.
