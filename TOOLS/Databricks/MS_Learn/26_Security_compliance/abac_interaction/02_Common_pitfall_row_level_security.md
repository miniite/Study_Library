---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/abac_interaction/02_Common_pitfall_row_level_security"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/abac-interaction"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use RBAC with ABAC - Common pitfall: row-level security views built on `current_user()`

[← How identity functions behave when assuming a role](<01_How_identity_functions_behave_when.md>) · [Combined-use patterns →](<03_Combined_use_patterns.md>) · section 2/3 of [Use RBAC with ABAC](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how Databricks RBAC interacts with attribute-based access control (ABAC) in Unity Catalog, including identity-function behavior and combined-use patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/abac-interaction](https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/abac-interaction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A common pattern across ABAC and [table-level row filters](<../../27_Unity_Catalog/filters_and_masks/_index.md>) is to filter rows by joining against a [provisioning table](<../../27_Unity_Catalog/manually_apply/06_Use_mapping_tables_to_create_an_ac.md#use-mapping-tables-to-create-an-access-control-list>) (also called a mapping table or access-control list) keyed on the username returned by `current_user()`. For example:

```sql
CREATE OR REPLACE FUNCTION facility_filter(facility_id STRING)
RETURN EXISTS (
  SELECT 1
  FROM governance.user_facility_provisioning p
  WHERE p.user = current_user()
    AND p.facility_id = facility_id
);
```

When the same user assumes a role, `current_user()` no longer returns their username. It returns the role's name. Since the role isn't in the provisioning table, the filter returns no rows and the user appears to lose access to data they were granted.

### Add the role to the provisioning table

Treat the role as another principal in your provisioning data: insert one row per role with the facilities (or other attributes) that the role should see. The filter then matches whether the active identity is the user or the assumed role.
