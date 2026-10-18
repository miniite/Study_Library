---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tutorial_sql/03_Extend_Conditional_email_masking"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial-sql"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Configure ABAC with SQL - Extend: Conditional email masking

[← Step 2: Create the customers table](<02_Step_2_Create_the_customers_table.md>) · [Clean up →](<04_Clean_up.md>) · section 3/4 of [Tutorial: Configure ABAC with SQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Create ABAC row filter, column mask, and conditional email masking policies in Unity Catalog using SQL DDL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial-sql](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following steps extend the tutorial with consent-aware email masking. Customers who opted in (`has_consent = TRUE`) have their full email shown; others see only the first character and domain.

### Step 10: Create a consent-aware email masking UDF

This UDF takes two arguments:

- `email`: the actual email value from the matched column
- `consent`: the value of the `has_consent` column on the same row

```sql
CREATE OR REPLACE FUNCTION mask_email_by_consent(email STRING, consent BOOLEAN)
RETURNS STRING
RETURN CASE
  WHEN consent = TRUE THEN email
  ELSE CONCAT(LEFT(email, 1), '***@', SUBSTRING_INDEX(email, '@', -1))
END;
```

### Step 11: Create the conditional email masking policy

This policy targets columns tagged `pii = email` and passes the `has_consent` column to the UDF.

Note

The `has_consent` column was tagged with the `consent` governed tag in [Step 3](#step-3-add-governed-tags-to-columns). This is required because `USING COLUMNS` can only reference columns that are matched via `MATCH COLUMNS`. Even though `has_consent` is not being masked, it must be tagged so the policy can pass its value to the UDF.

```sql
CREATE POLICY mask_email_by_consent_policy
ON SCHEMA abac_tutorial.customers
COLUMN MASK mask_email_by_consent
TO `account users`
FOR TABLES
MATCH COLUMNS has_tag_value('pii', 'email') AS email_col,
  has_tag('consent') AS consent_col
ON COLUMN email_col
USING COLUMNS (consent_col);
```

### Step 12: Test conditional email masking

Run the following query to verify that all three policies are working together.

```sql
SELECT * FROM abac_tutorial.customers.profiles;
```

Customers with `has_consent = TRUE` have their full email shown. Customers with `has_consent = FALSE` see a masked version. SSNs remain fully masked, and only non-EU customers are returned.

| first\_name | has\_consent | email | ssn\_number |
| --- | --- | --- | --- |
| John | TRUE | [john.doe@example.com](mailto:john.doe@example.com) | \*\*\*-\*\*-\*\*\*\* |
| Jane | FALSE | j\*\*\*@example.com | \*\*\*-\*\*-\*\*\*\* |
| Alice | TRUE | [alice.j@example.com](mailto:alice.j@example.com) | \*\*\*-\*\*-\*\*\*\* |
| Bob | FALSE | b\*\*\*@example.com | \*\*\*-\*\*-\*\*\*\* |
| Charlie | TRUE | [charlie.d@example.com](mailto:charlie.d@example.com) | \*\*\*-\*\*-\*\*\*\* |
| Emily | FALSE | e\*\*\*@example.com | \*\*\*-\*\*-\*\*\*\* |
| Frank | TRUE | [frank.m@example.com](mailto:frank.m@example.com) | \*\*\*-\*\*-\*\*\*\* |
| Grace | TRUE | [grace.w@example.com](mailto:grace.w@example.com) | \*\*\*-\*\*-\*\*\*\* |
| Hank | FALSE | h\*\*\*@example.com | \*\*\*-\*\*-\*\*\*\* |
| Ivy | TRUE | [ivy.taylor@example.com](mailto:ivy.taylor@example.com) | \*\*\*-\*\*-\*\*\*\* |

## Summary

This tutorial demonstrated three ABAC patterns:

- **Row filtering**: hide rows based on column values matched by governed tags
- **Column masking**: mask columns matched by governed tags
- **Conditional masking**: mask a column based on another column's value on the same row, by tagging the context column and passing it to the UDF via `USING COLUMNS`
