---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/mapping_tables/04_Step_4_Create_the_mapping_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use mapping tables for dynamic access control - Step 4: Create the mapping table

[← Step 2: Build sample data](<03_Step_2_Build_sample_data.md>) · [Step 6: Create the column mask UDF →](<05_Step_6_Create_the_column_mask_UDF.md>) · section 4/8 of [Use mapping tables for dynamic access control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Tutorial: use a mapping table to implement dynamic row-level and column-level access control without managing groups or rewriting ABAC policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Instead of creating groups for every region, department, and clearance combination, you maintain one table with one row per user. The `pii_access` column controls how PII columns appear:

- `full` — see the actual value (for standard-priority orders)
- `masked` — see a partial value such as `A***` or `o***@acme.com`
- `none` — see `***REDACTED***`

The `expires_on` column sets an expiration date for each access entry. After this date, the row filter UDF stops matching the entry and the user silently loses access with no manual revocation needed. This is useful for contractors, temporary data sharing agreements, or time-limited projects.

If a user needs access to multiple region and department combinations, add additional rows.

Note

Keep mapping tables small and simple. Each query against a protected table runs the row filter and column mask UDFs, which in turn query the mapping table. Large mapping tables and complex UDF logic can impact query performance. Use narrow schemas and keep UDF logic to a single lookup where possible.

```sql
CREATE OR REPLACE TABLE abac_tutorial.mapping_demo.user_access (
  user_email STRING,
  region STRING,
  department STRING,
  pii_access STRING,
  expires_on DATE
);

INSERT INTO abac_tutorial.mapping_demo.user_access VALUES
  (current_user(),      'us_east', 'engineering', 'masked', '2099-12-31'),
  ('bob@example.com',   'us_west', 'sales',       'full',   '2099-12-31'),
  ('carol@example.com', 'eu',      'engineering', 'none',   '2099-12-31'),
  ('david@example.com', 'apac',    'marketing',   'masked', '2099-12-31');
```

## Step 5: Create the row filter UDF

This UDF receives a row's `sales_region` and `dept` values (passed in by the policy via tag matching), looks up the current user in the mapping table, and returns `TRUE` only if a matching entry exists and has not expired. Users not in the mapping table, or whose access has expired, see no rows ([fail-closed design](<../policy_evaluation/_index.md>)).

```sql
CREATE OR REPLACE FUNCTION abac_tutorial.mapping_demo.access_filter(
  region_val STRING,
  dept_val STRING
)
RETURNS BOOLEAN
RETURN EXISTS (
  SELECT 1 FROM abac_tutorial.mapping_demo.user_access
  WHERE user_email = current_user()
    AND region = region_val
    AND department = dept_val
    AND expires_on >= current_date()
);
```
