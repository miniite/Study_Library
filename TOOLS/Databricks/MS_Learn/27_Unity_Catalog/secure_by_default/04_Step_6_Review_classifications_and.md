---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/secure_by_default/04_Step_6_Review_classifications_and"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secure new tables by default with control tags - Step 6: Review classifications and enable auto tagging

[← Step 5: Create a table and verify lockdown](<03_Step_5_Create_a_table_and_verify_l.md>) · [Step 9: Verify automatic inheritance for new tables →](<05_Step_9_Verify_automatic_inheritanc.md>) · section 4/5 of [Secure new tables by default with control tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Tutorial: automatically lock down new tables using schema-level control tags and ABAC policies, then release data column-by-column after a data steward review.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Once Data Classification scans the table (within 24 hours of enabling it), review the detections and enable auto tagging so that `class.*` tags are applied to both existing and future detections.

1. In Catalog Explorer, select your catalog and go to the **Details** tab.
2. Next to **Data Classification**, click **View results**.
3. Review the detections and provide feedback on any mistakes by clicking the **Exclude** icon next to incorrect detections.
4. Enable automatic tagging for the classification tags you want applied. Tags populate in the next scan (within 24 hours).

For details on the Data Classification UI and automatic tagging, see [View classification results](<../data_classification/04_View_classification_results.md#view-classification-results>) and [Enable automatic tagging](<../data_classification/04_View_classification_results.md#enable-automatic-tagging>).

For this tutorial, run the following to simulate the `class.*` tags that auto tagging would apply, so you can see the end-to-end flow without waiting for a background scan.

```sql
-- Simulate Data Classification tags (in production, these are applied automatically)
ALTER TABLE abac_tutorial.secure_default.employee_directory
  ALTER COLUMN full_name SET TAGS ('class.name' = '');
ALTER TABLE abac_tutorial.secure_default.employee_directory
  ALTER COLUMN personal_email SET TAGS ('class.email_address' = '');
ALTER TABLE abac_tutorial.secure_default.employee_directory
  ALTER COLUMN ssn_number SET TAGS ('class.us_ssn' = '');
ALTER TABLE abac_tutorial.secure_default.employee_directory
  ALTER COLUMN phone SET TAGS ('class.phone_number' = '');
```

## Step 7: Create the reviewed policy

When a table is marked as `reviewed`, only columns tagged with `class.*` tags are masked. Non-classified columns become visible.

```sql
CREATE POLICY review_complete_policy
ON SCHEMA abac_tutorial.secure_default
COLUMN MASK system.data_classification.mask_value
TO `account users`
FOR TABLES
WHEN has_tag_value('review_status', 'reviewed')
MATCH COLUMNS (
  has_tag('class.name')
  OR has_tag('class.email_address')
  OR has_tag('class.us_ssn')
  OR has_tag('class.phone_number')
  OR has_tag('class.credit_card')
  OR has_tag('class.date_of_birth')
) AS m
ON COLUMN m;
```

## Step 8: Flip the control tag and verify

Mark the table as reviewed. The table-level `reviewed` tag overrides the inherited schema-level `pending` tag, so the pending policy no longer applies and the reviewed policy takes over.

```sql
ALTER TABLE abac_tutorial.secure_default.employee_directory
  SET TAGS ('review_status' = 'reviewed');
```

Run the following query to confirm the change. Columns with `class.*` tags (`full_name`, `personal_email`, `ssn_number`, `phone`) remain masked. Non-classified columns (`id`, `office_location`, `title`, `team`) are now visible.

```sql
SELECT * FROM abac_tutorial.secure_default.employee_directory;
```
