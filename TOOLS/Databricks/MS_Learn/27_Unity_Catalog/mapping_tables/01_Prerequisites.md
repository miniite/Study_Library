---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/mapping_tables/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use mapping tables for dynamic access control - Prerequisites

[← overview](<_index.md>) · [Step 1: Create governed tags →](<02_Step_1_Create_governed_tags.md>) · section 1/8 of [Use mapping tables for dynamic access control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Tutorial: use a mapping table to implement dynamic row-level and column-level access control without managing groups or rewriting ABAC policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Databricks Runtime 16.4 or above, or serverless compute.
- Account admin or workspace admin permissions (to create governed tags).
- `MANAGE` permission on the target catalog or schema.
- `EXECUTE` on the UDFs.
- A SQL notebook or query editor.

## Scenario

Your organization has employees across four regions (US East, US West, EU, APAC) and four departments. Each user should see only the rows that match their region and department, and PII columns should be masked based on two factors: the user's clearance level (`full`, `masked`, or `none`) stored in a mapping table, and the order's `order_priority`.

With a group-based approach, you need a group for every region-department combination. For example, you need 16 groups for four regions and four departments. Adding PII clearance tiers triples that count. Each new region or department requires new groups and policy updates.

The mapping table approach replaces this with a single lookup table: one row per user, one column per access dimension. To change a user's access, you update a row.
