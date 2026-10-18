---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/mapping_tables/02_Step_1_Create_governed_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use mapping tables for dynamic access control - Step 1: Create governed tags

[← Prerequisites](<01_Prerequisites.md>) · [Step 2: Build sample data →](<03_Step_2_Build_sample_data.md>) · section 2/8 of [Use mapping tables for dynamic access control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Tutorial: use a mapping table to implement dynamic row-level and column-level access control without managing groups or rewriting ABAC policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before running any SQL, create the following governed tags in the Catalog Explorer UI (**Catalog** > **Govern** > **Governed Tags** > **Create governed tag**):

| Tag key | Allowed values |
| --- | --- |
| `region` | *(key-only tag)* |
| `department` | *(key-only tag)* |
| `pii` | `name`, `email` |
| `priority` | *(key-only tag)* |

The `region` and `department` tags tell the row filter policy which columns to pass to the filter UDF. The `pii` tag tells the column mask policies which columns to mask and what PII type they contain. The `priority` tag lets the column mask policies pass the `order_priority` value to the mask UDF for conditional masking.

Warning

Tag data is stored as plain text and may be replicated globally. Do not use tag names, values, or descriptors that could compromise the security of your resources. For example, do not use tag names, values or descriptors that contain personal or sensitive information.
