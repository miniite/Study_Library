---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tutorial/06_Step_9_Test_your_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Configure ABAC - Step 9: Test your policy

[← Step 8: Create a column mask policy](<05_Step_8_Create_a_column_mask_policy.md>) · [overview ↑](<_index.md>) · section 6/6 of [Tutorial: Configure ABAC](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Create an attribute-based access control (ABAC) policy in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Return to your notebook and run the following command:

```sql
SELECT * FROM abac.customers.profiles
```

The SSNs now return as `***-**-****`. Only non-EU residents are returned because the row filter mask is also enabled.

| First\_Name | Last\_Name | Phone\_Number | Address | SSN |
| --- | --- | --- | --- | --- |
| Jane | Smith | 234-567-8901 | 456 Oak St, CA | \*\*\*-\*\*-\*\*\*\* |
| Alice | Johnson | 345-678-9012 | 789 Pine St, TX | \*\*\*-\*\*-\*\*\*\* |
| Charlie | Davis | 567-890-1234 | 654 Cedar St, IL | \*\*\*-\*\*-\*\*\*\* |
| Grace | Wilson | 890-123-4567 | 852 Elm St, NV | \*\*\*-\*\*-\*\*\*\* |
| Bob | Brown | 456-789-0123 | 321 Maple St, FL | \*\*\*-\*\*-\*\*\*\* |
| Hank | Moore | 901-234-5678 | 963 Walnut St, CO | \*\*\*-\*\*-\*\*\*\* |
| Ivy | Taylor | 012-345-6789 | 159 Aspen St, AZ | \*\*\*-\*\*-\*\*\*\* |
| Emily | White | 678-901-2345 | 987 Birch St, WA | \*\*\*-\*\*-\*\*\*\* |
| Frank | Miller | 789-012-3456 | 741 Spruce St, WA | \*\*\*-\*\*-\*\*\*\* |
| John | Doe | 123-456-7890 | 123 Main St, NY | \*\*\*-\*\*-\*\*\*\* |
