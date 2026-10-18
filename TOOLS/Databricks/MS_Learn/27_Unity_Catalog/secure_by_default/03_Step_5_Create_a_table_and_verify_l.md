---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/secure_by_default/03_Step_5_Create_a_table_and_verify_l"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secure new tables by default with control tags - Step 5: Create a table and verify lockdown

[← Step 4: Create the pending review policy](<02_Step_4_Create_the_pending_review_p.md>) · [Step 6: Review classifications and enable auto tagging →](<04_Step_6_Review_classifications_and.md>) · section 3/5 of [Secure new tables by default with control tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Tutorial: automatically lock down new tables using schema-level control tags and ABAC policies, then release data column-by-column after a data steward review.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a table in the schema. It inherits `review_status = pending` from the schema, so all columns are masked immediately.

```sql
CREATE OR REPLACE TABLE abac_tutorial.secure_default.employee_directory (
  id INT,
  full_name STRING,
  personal_email STRING,
  ssn_number STRING,
  phone STRING,
  office_location STRING,
  title STRING,
  team STRING
);

INSERT INTO abac_tutorial.secure_default.employee_directory VALUES
  (1, 'Alice Johnson',  'alice.j@gmail.com',    '123-45-6789', '555-0101', 'NYC HQ Floor 12',    'Staff Engineer',      'Platform'),
  (2, 'Bob Smith',      'bob.smith@yahoo.com',  '234-56-7890', '555-0202', 'LA Office Suite 4',  'Sales Director',      'Enterprise'),
  (3, 'Carol White',    'carol.w@outlook.com',  '345-67-8901', '555-0303', 'Chicago Rm 301',     'Senior Engineer',     'Platform'),
  (4, 'David Lee',      'david.lee@gmail.com',  '456-78-9012', '555-0404', 'Houston Floor 2',    'Marketing Lead',      'Growth'),
  (5, 'Eva Martinez',   'eva.m@hotmail.com',    '567-89-0123', '555-0505', 'Phoenix Building B', 'HR Business Partner', 'People');
```

Run the following query to confirm that all columns are masked.

```sql
SELECT * FROM abac_tutorial.secure_default.employee_directory;
```
