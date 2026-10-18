---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/secure_by_default/02_Step_4_Create_the_pending_review_p"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secure new tables by default with control tags - Step 4: Create the pending review policy

[← Prerequisites + Scenario](<01_Prerequisites_Scenario.md>) · [Step 5: Create a table and verify lockdown →](<03_Step_5_Create_a_table_and_verify_l.md>) · section 2/5 of [Secure new tables by default with control tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Tutorial: automatically lock down new tables using schema-level control tags and ABAC policies, then release data column-by-column after a data steward review.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a table has `review_status = pending`, all columns are masked. `MATCH COLUMNS TRUE` matches every column regardless of tags.

`system.data_classification.mask_value` is a type-aware masking function provided by Azure Databricks. It returns a safe placeholder based on the runtime data type. For example, it returns `0` for integers, `DATE '1970-01-01'` for dates, and a SHA-256 hash for strings. No custom UDF is needed.

```sql
CREATE POLICY review_pending_policy
ON SCHEMA abac_tutorial.secure_default
COLUMN MASK system.data_classification.mask_value
TO `account users`
FOR TABLES
WHEN has_tag_value('review_status', 'pending')
MATCH COLUMNS TRUE AS m ON COLUMN m;
```

Note

To exempt specific groups from the policy, add an `EXCEPT` clause. For example, `` TO `account users` EXCEPT `data_admins` `` lets members of the `data_admins` group bypass the mask and see unmasked data.
