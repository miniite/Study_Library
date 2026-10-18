---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/multi_domain/04_Step_4_Create_the_UDFs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Implement multi-domain column masking with sensitivity tiers - Step 4: Create the UDFs

[← Step 3: Apply governed tags](<03_Step_3_Apply_governed_tags.md>) · [Step 5: Create the row filter policies →](<05_Step_5_Create_the_row_filter_polic.md>) · section 4/9 of [Implement multi-domain column masking with sensitivity tiers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Tutorial: implement domain-aware column masking with sensitivity tiers and region-based row filtering using AND conditions in ABAC MATCH COLUMNS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The row filter UDF accepts the row's region value and an allowed region as a static argument, and returns `TRUE` when they match. Passing the allowed region as a constant keeps the UDF simple and reusable. Each row filter policy targets one group and passes the region that group is authorized to see.

```sql
CREATE OR REPLACE FUNCTION abac_tutorial.domain_demo.region_filter(region_val STRING, allowed_region STRING)
RETURNS BOOLEAN
RETURN region_val = allowed_region;
```

Create a partial mask UDF for internal columns and a full redact UDF for confidential columns.

```sql
CREATE OR REPLACE FUNCTION abac_tutorial.domain_demo.partial_mask(val STRING)
RETURNS STRING
RETURN CONCAT(LEFT(val, 1), '***');

CREATE OR REPLACE FUNCTION abac_tutorial.domain_demo.redact(val STRING)
RETURNS STRING
RETURN '***REDACTED***';
```
