---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tutorial/04_Step_6_Test_your_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Configure ABAC - Step 6: Test your policy

[← Step 5: Create a row filter policy](<03_Step_5_Create_a_row_filter_policy.md>) · [Step 8: Create a column mask policy →](<05_Step_8_Create_a_column_mask_policy.md>) · section 4/6 of [Tutorial: Configure ABAC](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Create an attribute-based access control (ABAC) policy in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Return to your notebook and run the following command:

```sql
SELECT DISTINCT * FROM abac.customers.profiles
```

Only the non-EU resident rows are returned.

| First\_Name | Last\_Name | Phone\_Number | Address | SSN |
| --- | --- | --- | --- | --- |
| Grace | Wilson | 890-123-4567 | 852 Elm St, NV | 890-12-3456 |
| Alice | Johnson | 345-678-9012 | 789 Pine St, TX | 345-67-8901 |
| Ivy | Taylor | 012-345-6789 | 159 Aspen St, AZ | 012-34-5678 |
| Frank | Miller | 789-012-3456 | 741 Spruce St, WA | 789-01-2345 |
| Jane | Smith | 234-567-8901 | 456 Oak St, CA | 234-56-7890 |
| John | Doe | 123-456-7890 | 123 Main St, NY | 123-45-6789 |
| Charlie | Davis | 567-890-1234 | 654 Cedar St, IL | 567-89-0123 |
| Emily | White | 678-901-2345 | 987 Birch St, WA | 678-90-1234 |
| Hank | Moore | 901-234-5678 | 963 Walnut St, CO | 901-23-4567 |
| Bob | Brown | 456-789-0123 | 321 Maple St, FL | 456-78-9012 |

You can continue to create a column mask policy.

## Step 7: Create a UDF to mask SSNs

1. Add the following command to the notebook and run it:

```sql
-- Masks any SSN input by returning a fully masked value
CREATE FUNCTION mask_SSN(ssn STRING)
RETURN '***-**-****' ;
```

This UDF returns a fully masked SSN string ('\*\*\*-\*\*-\*\*\*\*').
