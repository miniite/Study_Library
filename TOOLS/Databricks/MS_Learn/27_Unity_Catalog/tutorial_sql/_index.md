---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tutorial_sql"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial-sql"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Configure ABAC with SQL

**Learn page, split into 4 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - Create ABAC row filter, column mask, and conditional email masking policies in Unity Catalog using SQL DDL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial-sql](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial shows you how to configure row filter and column mask ABAC policies in Unity Catalog using SQL. For the Catalog Explorer UI-based version, see [Tutorial: Configure ABAC](<../tutorial/_index.md>).

In this example, an analytics team cannot access EU customer records, and SSNs are always masked. Customers who have consented to data sharing have their full email shown. Others see a masked version only.

This tutorial includes the following steps:

1. Create governed tags
2. Create a Unity Catalog catalog, schema, and table
3. Apply governed tags to columns
4. Create a UDF to detect EU addresses
5. Create a row filter policy
6. Test the row filter
7. Create a UDF to mask SSNs
8. Create a column mask policy
9. Test the column mask

After completing these steps, you can optionally extend the tutorial with conditional email masking (steps 10–12).

## Sections (read in order)

1. [Prerequisites + Step 1: Create governed tags](<01_Prerequisites_Step_1_Create_govern.md>)
2. [Step 2: Create the customers table](<02_Step_2_Create_the_customers_table.md>)
3. [Extend: Conditional email masking](<03_Extend_Conditional_email_masking.md>)
4. [Clean up](<04_Clean_up.md>)
