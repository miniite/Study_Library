---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/abac_interaction/03_Combined_use_patterns"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/abac-interaction"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use RBAC with ABAC - Combined-use patterns

[← Common pitfall: row-level security views built on `current_user()`](<02_Common_pitfall_row_level_security.md>) · [overview ↑](<_index.md>) · section 3/3 of [Use RBAC with ABAC](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how Databricks RBAC interacts with attribute-based access control (ABAC) in Unity Catalog, including identity-function behavior and combined-use patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/abac-interaction](https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/abac-interaction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following are examples of how customers use RBAC and ABAC together to solve real access-control problems. These are starting points, not exhaustive recipes.

### Per-project row filters keyed on the assumed role

Filtering rows by project is a common need in clinical trial research, contract marketing, client consulting, and other settings where one team works across several isolated projects. The following example uses clinical trials, but the pattern generalizes to any per-project data isolation.

A clinical research org runs several concurrent trials, each in its own access role. Tag each table with the project identifier. Users see only the rows for the project whose role they have currently assumed.

Setup:

- Tables under `clinical_trials.*` have a `project_id` column tagged with the [governed tag](<../../27_Unity_Catalog/governed_tags/_index.md>) key `project`.
- Each project has a corresponding access role named `role-<project>` (for example, `role-alpha`, `role-beta`).
- Users have Assume permission only on the roles for projects they work on.

Row filter UDF:

```sql
CREATE FUNCTION project_match(project_id STRING) RETURNS BOOLEAN
DETERMINISTIC
RETURN current_user() = CONCAT('role-', project_id);
```

Policy:

```sql
CREATE POLICY per_project_row_filter
ON CATALOG clinical_trials
ROW FILTER project_match
TO `account users`
FOR TABLES
MATCH COLUMNS has_tag('project') AS project
USING COLUMNS (project);
```

This UDF correlates the active identity with each row's `project` tag value, so principal-targeting clauses like `TO` / `EXCEPT` can't express it — those target principals, not row content. As the [principal-targeting guidance](<../../27_Unity_Catalog/best_practices.md#to-except>) explains, prefer `TO` / `EXCEPT` for simple principal scoping and reserve identity functions inside a UDF for cases like this one, where a single rule depends on both the active identity and the row's content.

A single policy covers every project: `USING COLUMNS (project)` passes each row's `project` tag value into the UDF, so you don't need a separate policy per project. For the general form of this technique — driving row access from a lookup table instead of role-name matching — see [Use mapping tables for dynamic access control](<../../27_Unity_Catalog/mapping_tables/_index.md>).

Behavior:

- A user acting as their user identity sees **no rows** in any `clinical_trials` table. `current_user()` returns their username, which never matches the `role-*` naming pattern. This is the intended default-deny.
- A user assuming `role-alpha` sees only rows where `project_id` equals `alpha`. Switching to `role-beta` swaps the visible data without re-querying anything else.

### PII masking relaxed for users acting as a designated role

By default, PII columns (SSN, email, phone) appear masked for everyone. To see the raw values, a user must explicitly assume a designated PII-cleared role. Audit logs record the role-assumption event, so "I needed to look at real PII" becomes an auditable opt-in instead of an ambient permission.

Setup:

- Sensitive columns are tagged with the [governed tag](<../../27_Unity_Catalog/governed_tags/_index.md>) key `pii` (allowed values such as `ssn`, `email`, `phone`).
- An access role named `role-pii-cleared` is granted Assume to the users who are cleared to view raw PII.

Column mask UDF (static — the policy targets which principals to mask):

```sql
CREATE FUNCTION mask_pii(val STRING) RETURNS STRING
DETERMINISTIC
RETURN '***';
```

Policy:

```sql
CREATE POLICY pii_default_mask
ON CATALOG customer_data
COLUMN MASK mask_pii
TO `account users`
EXCEPT `role-pii-cleared`
FOR TABLES
MATCH COLUMNS has_tag('pii') AS pii_col
ON COLUMN pii_col;
```

The `EXCEPT` clause excludes `role-pii-cleared` from the policy entirely, so the UDF is never invoked when that role is the active identity. See [Prefer TO/EXCEPT for principal targeting](<../../27_Unity_Catalog/best_practices.md#to-except>) for the general guidance on principal targeting via `TO` / `EXCEPT`.

Behavior:

- A user acting as their user identity sees `***` in every PII column. This is the default state for everyone, including users who have Assume permission on `role-pii-cleared`.
- After assuming `role-pii-cleared`, the policy no longer applies to the session, and the same user sees the raw values.
- Audit log entries for the session record `identity_metadata.run_as = role-pii-cleared`, so reviewers can see exactly when PII was unmasked and by whom.

### Sensitivity-tier policies that vary by assumed role

Data is classified into sensitivity tiers (`internal`, `confidential`, `restricted`). Each tier has a corresponding access role, with `restricted` implying access to `confidential` and `internal` as well. A single row filter UDF gates row visibility by comparing each row's tier against the user's assumed role.

Setup:

- Tables have a `sensitivity_level` column tagged with the [governed tag](<../../27_Unity_Catalog/governed_tags/_index.md>) key `sensitivity` (allowed values: `internal`, `confidential`, `restricted`).
- Three access roles: `role-sens-internal`, `role-sens-confidential`, `role-sens-restricted`.

Row filter UDF:

```sql
CREATE FUNCTION sensitivity_allowed(row_sensitivity STRING) RETURNS BOOLEAN
DETERMINISTIC
RETURN CASE
  WHEN current_user() = 'role-sens-restricted' THEN TRUE
  WHEN current_user() = 'role-sens-confidential' THEN row_sensitivity IN ('internal', 'confidential')
  WHEN current_user() = 'role-sens-internal' THEN row_sensitivity = 'internal'
  ELSE FALSE
END;
```

Policy:

```sql
CREATE POLICY sensitivity_filter
ON CATALOG corp_data
ROW FILTER sensitivity_allowed
TO `account users`
FOR TABLES
MATCH COLUMNS has_tag('sensitivity') AS sens
USING COLUMNS (sens);
```

Because a role is not a member of itself, this UDF compares `current_user()` against each role name rather than testing membership with `is_account_group_member()`. See the [note above](#identity-function-behavior) for why membership tests don't match the assumed role. See [Performance considerations for row filter and column mask policies](<../../27_Unity_Catalog/performance/_index.md>) for performance characteristics of identity functions in UDFs.

Behavior:

- A user acting as their user identity sees **no rows**. The `ELSE FALSE` branch matches anything that isn't one of the three roles. As in the per-project example above, this is the intended default-deny.
- Assuming `role-sens-internal` reveals only `internal` rows.
- Assuming `role-sens-confidential` reveals `internal` and `confidential` rows.
- Assuming `role-sens-restricted` reveals all rows.

Users assume the highest tier they need for the session; the filter automatically excludes everything above that tier without requiring the user to know which tables hold which classifications.

## Audit attribution

Both ABAC policy evaluations and the underlying queries respect the RBAC `run_as` / `run_by` attribution. Audit log entries record `identity_metadata.run_by` as the authenticating user and `identity_metadata.run_as` as the assumed role, regardless of which ABAC policies were applied during evaluation. See [Audit log system table reference](<../../25_Administration/audit_logs.md>) for the full audit-log schema.

## Next steps

| Resource | Description |
| --- | --- |
| [Model exclusive access](<../exclusive_access/_index.md>) | Apply patterns for setting up exclusive access using either an account-local group or a group synced from Microsoft Entra ID. |
| [Switch roles](<../switch_roles.md>) | Assume a role using the role switcher, dedicated access mode clusters, the CLI, the API, or third-party BI tools. |
| [Manage permissions on a group](<../../25_Administration/manage_groups/_index.md>) | Grant or revoke Assume on a group so users can assume the corresponding role. |
| [Attribute-based access control in Unity Catalog](<../../27_Unity_Catalog/abac.md>) | Learn how governed tags, policies, and policy evaluation work. |
