---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tutorial_sql/01_Prerequisites_Step_1_Create_govern"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial-sql"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Configure ABAC with SQL - Prerequisites + Step 1: Create governed tags

[← overview](<_index.md>) · [Step 2: Create the customers table →](<02_Step_2_Create_the_customers_table.md>) · section 1/4 of [Tutorial: Configure ABAC with SQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Create ABAC row filter, column mask, and conditional email masking policies in Unity Catalog using SQL DDL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial-sql](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- Databricks Runtime 16.4 or above, or serverless compute.
- Account admin or workspace admin permissions (to create governed tags).
- `MANAGE` permission on the target catalog or schema.
- `EXECUTE` on the UDFs.

Compute running older runtimes cannot access tables secured by ABAC.

[Governed tags](<../governed_tags/_index.md>) are key-value pairs defined at the account level. ABAC policies use them to discover which columns to filter or mask. In this tutorial, you create two governed tags:

- A `pii` tag with three allowed values: `ssn`, `address`, and `email`
- A `consent` key-only tag (no allowed values) to identify consent columns

To create a governed tag, you must have the governed tag CREATE permission at the account level. Account and workspace admins have CREATE by default.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the ![Shield icon.](<../../_media/shieldicon_c07121_a04be1.svg>) **Govern** button.
3. In the dropdown menu, click **Governed Tags**.
4. Click **Create governed tag**.
5. For the tag key, enter `pii`.
6. Enter a description for the governed tag.
7. For allowed values, enter: `ssn`, `address`, and `email`. Only these values can be assigned to this tag key.
8. Click **Create**.
9. Repeat steps 4–8 to create a second governed tag with the key `consent`. Leave the allowed values empty (key-only tag).

Warning

Tag data is stored as plain text and may be replicated globally. Do not use tag names, values, or descriptors that could compromise the security of your resources. For example, do not use tag names, values or descriptors that contain personal or sensitive information.
