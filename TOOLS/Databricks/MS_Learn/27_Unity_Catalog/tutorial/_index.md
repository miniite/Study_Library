---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Configure ABAC

**Learn page, split into 6 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Create an attribute-based access control (ABAC) policy in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial shows you how to configure row filter and column mask attribute-based access control (ABAC) policies in Unity Catalog using the Catalog Explorer UI. For a fully SQL-based version that also covers conditional email masking, see [Tutorial: Configure ABAC with SQL](<../tutorial_sql/_index.md>).

In this example, a US analytics team should not be able to access EU customer records or SSNs. However, they should be able to access other customers and customer data in the same table. This tutorial includes the following steps:

1. Create a governed tag
2. Create a Unity Catalog catalog, schema, and table
3. Apply governed tags to columns
4. Create a UDF for hiding EU customer data
5. Create a row filter policy
6. Create a UDF for hiding SSNs
7. Create a column mask policy
8. Select your table using the policies

For a demo of configuring ABAC, see [Discover Attribute-Based Access Control (ABAC) with Unity Catalog](https://app.getreprise.com/launch/G6Y2D0n/).

## Sections (read in order)

1. [Prerequisites + Step 1: Create a governed tag](<01_Prerequisites_Step_1_Create_a_gove.md>)
2. [Step 2: Create the customers table](<02_Step_2_Create_the_customers_table.md>)
3. [Step 5: Create a row filter policy](<03_Step_5_Create_a_row_filter_policy.md>)
4. [Step 6: Test your policy](<04_Step_6_Test_your_policy.md>)
5. [Step 8: Create a column mask policy](<05_Step_8_Create_a_column_mask_policy.md>)
6. [Step 9: Test your policy](<06_Step_9_Test_your_policy.md>)
