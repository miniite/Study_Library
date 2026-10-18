---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tutorial_sql/04_Clean_up"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial-sql"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Configure ABAC with SQL - Clean up

[← Extend: Conditional email masking](<03_Extend_Conditional_email_masking.md>) · [overview ↑](<_index.md>) · section 4/4 of [Tutorial: Configure ABAC with SQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Create ABAC row filter, column mask, and conditional email masking policies in Unity Catalog using SQL DDL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial-sql](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To remove all objects created in this tutorial, run the following. If you skipped the conditional email masking steps, the `DROP POLICY mask_email_by_consent_policy` and `DROP FUNCTION mask_email_by_consent` statements fail, which is expected.

```sql
DROP POLICY hide_eu_customers ON SCHEMA abac_tutorial.customers;
DROP POLICY redact_ssn_policy ON SCHEMA abac_tutorial.customers;
DROP POLICY mask_email_by_consent_policy ON SCHEMA abac_tutorial.customers;
DROP FUNCTION IF EXISTS abac_tutorial.customers.is_not_eu_address;
DROP FUNCTION IF EXISTS abac_tutorial.customers.redact_ssn;
DROP FUNCTION IF EXISTS abac_tutorial.customers.mask_email_by_consent;
DROP TABLE IF EXISTS abac_tutorial.customers.profiles;
DROP SCHEMA IF EXISTS abac_tutorial.customers CASCADE;
```

To remove the `pii` and `consent` governed tags, use the Catalog Explorer UI.
