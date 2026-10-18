---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/mapping_tables/06_Step_7_Create_the_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use mapping tables for dynamic access control - Step 7: Create the policies

[← Step 6: Create the column mask UDF](<05_Step_6_Create_the_column_mask_UDF.md>) · [Step 8: Verify the results →](<07_Step_8_Verify_the_results.md>) · section 6/8 of [Use mapping tables for dynamic access control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Tutorial: use a mapping table to implement dynamic row-level and column-level access control without managing groups or rewriting ABAC policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create three policies, all driven by the same mapping table. Both column mask policies use the same `pii_mask` function. The `pii_type` argument tells the function which masking style to apply, so you don't need a separate UDF per column type.

The `priority` governed tag is used in `MATCH COLUMNS` to match the `order_priority` column and pass its value to the mask UDF as `order_pri`. This is how conditional masking is implemented: the policy passes the row's priority value to the UDF at query time.

```sql
CREATE POLICY user_access_filter
ON SCHEMA abac_tutorial.mapping_demo
ROW FILTER abac_tutorial.mapping_demo.access_filter
TO `account users`
FOR TABLES
MATCH COLUMNS has_tag('region') AS r, has_tag('department') AS d
USING COLUMNS (r, d);
```

```sql
CREATE POLICY pii_mask_name
ON SCHEMA abac_tutorial.mapping_demo
COLUMN MASK abac_tutorial.mapping_demo.pii_mask
TO `account users`
FOR TABLES
MATCH COLUMNS has_tag_value('pii', 'name') AS m,
  has_tag('priority') AS pri
ON COLUMN m
USING COLUMNS ('name', pri);

CREATE POLICY pii_mask_email
ON SCHEMA abac_tutorial.mapping_demo
COLUMN MASK abac_tutorial.mapping_demo.pii_mask
TO `account users`
FOR TABLES
MATCH COLUMNS has_tag_value('pii', 'email') AS m,
  has_tag('priority') AS pri
ON COLUMN m
USING COLUMNS ('email', pri);
```
