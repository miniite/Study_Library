---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/secure_by_default"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secure new tables by default with control tags

**Learn page, split into 5 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default)

<!-- explainer:start -->
> **From Microsoft Learn** - Tutorial: automatically lock down new tables using schema-level control tags and ABAC policies, then release data column-by-column after a data steward review.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial shows how to lock down new tables automatically and release them only after a data steward has reviewed and classified their contents. It uses:

- A schema-level `review_status` control tag so every new table in the schema is masked by default
- [Data Classification](<../data_classification/_index.md>) to automatically detect and tag sensitive columns with `class.*` system tags
- The built-in `system.data_classification.mask_value` function for type-aware masking
- Two policies: one that masks all columns while a table is pending review, and one that masks only classified columns after review

## Sections (read in order)

1. [Prerequisites + Scenario](<01_Prerequisites_Scenario.md>)
2. [Step 4: Create the pending review policy](<02_Step_4_Create_the_pending_review_p.md>)
3. [Step 5: Create a table and verify lockdown](<03_Step_5_Create_a_table_and_verify_l.md>)
4. [Step 6: Review classifications and enable auto tagging](<04_Step_6_Review_classifications_and.md>)
5. [Step 9: Verify automatic inheritance for new tables](<05_Step_9_Verify_automatic_inheritanc.md>)
