---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/multi_domain/08_Why_this_pattern_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Implement multi-domain column masking with sensitivity tiers - Why this pattern works

[← Step 7: Verify the results](<07_Step_7_Verify_the_results.md>) · [Clean up →](<09_Clean_up.md>) · section 8/9 of [Implement multi-domain column masking with sensitivity tiers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Tutorial: implement domain-aware column masking with sensitivity tiers and region-based row filtering using AND conditions in ABAC MATCH COLUMNS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each column has exactly one `domain` value and one `sensitivity` value, so each column is matched by exactly one policy per user. There are no policy conflicts.

The `EXCEPT` clause is the key. Each policy applies to `account users` except the domain group that owns those columns. If you're in the owning group, the policy doesn't apply and you see the raw data. If you aren't, the policy applies and the data is masked. Multi-group users benefit naturally: a user in both `hr_team` and `marketing_team` is excluded from both sets of HR and Marketing policies.

Adding a new domain (for example, Legal) requires:

1. A new group (`legal_team`).
2. A new allowed value `legal` for the `domain` tag.
3. Two new policies (`mask_internal_legal`, `mask_confidential_legal`).
4. Tags on the new columns.

No existing policies need to change.
