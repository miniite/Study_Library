---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/multi_domain"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Implement multi-domain column masking with sensitivity tiers

**Learn page, split into 9 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain)

<!-- explainer:start -->
> **From Microsoft Learn** - Tutorial: implement domain-aware column masking with sensitivity tiers and region-based row filtering using AND conditions in ABAC MATCH COLUMNS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial shows how to implement domain-aware column masking with sensitivity tiers, combined with region-based row filtering. You use AND conditions in `MATCH COLUMNS` to target columns by both domain and sensitivity level, and `EXCEPT` clauses to exempt each domain's owning group from the corresponding mask policy.

## Sections (read in order)

1. [Prerequisites + Scenario](<01_Prerequisites_Scenario.md>)
2. [Step 2: Build sample data](<02_Step_2_Build_sample_data.md>)
3. [Step 3: Apply governed tags](<03_Step_3_Apply_governed_tags.md>)
4. [Step 4: Create the UDFs](<04_Step_4_Create_the_UDFs.md>)
5. [Step 5: Create the row filter policies](<05_Step_5_Create_the_row_filter_polic.md>)
6. [Step 6: Create the domain column mask policies](<06_Step_6_Create_the_domain_column_ma.md>)
7. [Step 7: Verify the results](<07_Step_7_Verify_the_results.md>)
8. [Why this pattern works](<08_Why_this_pattern_works.md>)
9. [Clean up](<09_Clean_up.md>)
