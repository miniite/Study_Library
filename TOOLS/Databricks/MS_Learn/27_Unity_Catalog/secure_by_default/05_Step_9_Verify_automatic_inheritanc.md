---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/secure_by_default/05_Step_9_Verify_automatic_inheritanc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secure new tables by default with control tags - Step 9: Verify automatic inheritance for new tables

[← Step 6: Review classifications and enable auto tagging](<04_Step_6_Review_classifications_and.md>) · [overview ↑](<_index.md>) · section 5/5 of [Secure new tables by default with control tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Tutorial: automatically lock down new tables using schema-level control tags and ABAC policies, then release data column-by-column after a data steward review.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create another table in the same schema. It inherits `review_status = pending` and is fully locked down automatically. No additional configuration is needed.

```sql
CREATE OR REPLACE TABLE abac_tutorial.secure_default.transaction_log (
  txn_id INT, account_holder STRING, amount DOUBLE, txn_date DATE, description STRING
);

INSERT INTO abac_tutorial.secure_default.transaction_log VALUES
  (1001, 'Alice Johnson', 2500.00, '2026-01-15', 'Wire transfer'),
  (1002, 'Bob Smith',     1800.00, '2026-01-16', 'Direct deposit'),
  (1003, 'Carol White',   4200.00, '2026-01-17', 'Invoice payment');
```

Run the following query to confirm that the new table is fully masked. After Data Classification scans it, only the `class.*`-tagged columns remain masked after you flip to `reviewed`.

```sql
SELECT * FROM abac_tutorial.secure_default.transaction_log;
```

## Clean up

To remove all objects created in this tutorial, run the following.

```sql
DROP POLICY review_pending_policy ON SCHEMA abac_tutorial.secure_default;
DROP POLICY review_complete_policy ON SCHEMA abac_tutorial.secure_default;
DROP TABLE IF EXISTS abac_tutorial.secure_default.employee_directory;
DROP TABLE IF EXISTS abac_tutorial.secure_default.transaction_log;
DROP SCHEMA IF EXISTS abac_tutorial.secure_default CASCADE;
DROP CATALOG IF EXISTS abac_tutorial;
```

To remove the `review_status` governed tag, use the Catalog Explorer UI.
