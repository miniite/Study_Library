---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/mapping_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use mapping tables for dynamic access control

**Learn page, split into 8 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables)

<!-- explainer:start -->
> **From Microsoft Learn** - Tutorial: use a mapping table to implement dynamic row-level and column-level access control without managing groups or rewriting ABAC policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial shows how to use a mapping table to control row-level and column-level access without managing a large number of groups. A single lookup table drives both row filtering and column masking. Access changes require only a row update. You don't need to create new groups or rewrite policies.

This tutorial also demonstrates conditional masking: PII columns are masked differently depending on the value of another column on the same row. Orders marked `confidential` have their PII fully redacted regardless of the user's clearance level.

For general guidance on mapping table design, see [Use mapping tables to create an access-control list](<../manually_apply/06_Use_mapping_tables_to_create_an_ac.md#use-mapping-tables-to-create-an-access-control-list>).

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Step 1: Create governed tags](<02_Step_1_Create_governed_tags.md>)
3. [Step 2: Build sample data](<03_Step_2_Build_sample_data.md>)
4. [Step 4: Create the mapping table](<04_Step_4_Create_the_mapping_table.md>)
5. [Step 6: Create the column mask UDF](<05_Step_6_Create_the_column_mask_UDF.md>)
6. [Step 7: Create the policies](<06_Step_7_Create_the_policies.md>)
7. [Step 8: Verify the results](<07_Step_8_Verify_the_results.md>)
8. [Step 9: Update access dynamically](<08_Step_9_Update_access_dynamically.md>)
