---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/mapping_tables/07_Step_8_Verify_the_results"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use mapping tables for dynamic access control - Step 8: Verify the results

[← Step 7: Create the policies](<06_Step_7_Create_the_policies.md>) · [Step 9: Update access dynamically →](<08_Step_9_Update_access_dynamically.md>) · section 7/8 of [Use mapping tables for dynamic access control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Tutorial: use a mapping table to implement dynamic row-level and column-level access control without managing groups or rewriting ABAC policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your mapping table entry gives you access to `us_east / engineering` with `masked` clearance. Run the following query to verify that you see only order #1, with PII partially masked.

```sql
SELECT * FROM abac_tutorial.mapping_demo.orders;
```

Order #1 has `order_priority = 'standard'`, so your `masked` clearance applies.

**Expected result for your user:**

| order\_id | customer\_name | customer\_email | sales\_region | dept | amount | order\_date | order\_priority |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `A***` | `o***@acme.com` | us\_east | engineering | 50000 | 2025-01-15 | standard |

**What other users see:**

| User | Visible orders | order\_priority | PII behavior |
| --- | --- | --- | --- |
| [bob@example.com](mailto:bob@example.com) (`full` clearance) | #4 (us\_west, sales) | confidential | `***REDACTED***` — confidential overrides `full` clearance |
| [carol@example.com](mailto:carol@example.com) (`none` clearance) | #5 (eu, engineering) | standard | `***REDACTED***` — `none` clearance means full redaction |
| [david@example.com](mailto:david@example.com) (`masked` clearance) | #7 (apac, marketing) | confidential | `***REDACTED***` — confidential overrides `masked` clearance |
| *(catalog owner)* | All 10 | — | All unmasked (owner is exempt from policies) |
| *(unlisted user)* | None | — | Row filter returns no rows |

Notice that bob has `full` clearance but still sees `***REDACTED***` because order #4 is `confidential`. This is conditional masking: the row's priority value overrides user clearance.
