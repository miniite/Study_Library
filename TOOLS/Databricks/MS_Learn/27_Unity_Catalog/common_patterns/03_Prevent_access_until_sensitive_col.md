---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/common_patterns/03_Prevent_access_until_sensitive_col"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Common patterns for row filtering and column masking - Prevent access until sensitive columns are tagged

[← Masking multiple column types with a single function](<02_Masking_multiple_column_types_with.md>) · [Consistent hashing (deterministic pseudonymization) →](<04_Consistent_hashing_deterministic_p.md>) · section 3/8 of [Common patterns for row filtering and column masking](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Common patterns for ABAC row filtering and column masking: type-safe masks, VARIANT for multi-type masking, fallback rules, and UDF examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A common governance pattern is to control access based on whether data has been classified. You can implement this with a default restrictive tag and policies that enforce different levels of protection depending on the classification status.

1. Apply a tag like `classification : unverified` to all new objects by default, through automation or through tag inheritance by applying the tag at the catalog or schema level, so that any new tables added to the catalog or schema automatically inherit the tag.
2. Create a row filter policy that blocks access to tables tagged `classification : unverified`.
3. Create a column mask policy that masks sensitive columns on tables where the `classification : unverified` tag is no longer present.
4. When a data steward completes classification, they update the tag. The blocking policy no longer matches, and the masking policy takes effect.

```sql
-- Block access to unverified tables for all non-admin users
CREATE FUNCTION catalog.schema.block_all() RETURNS BOOLEAN
  RETURN FALSE;

CREATE POLICY block_unverified
ON CATALOG my_catalog
ROW FILTER catalog.schema.block_all
TO `account users` EXCEPT `data_admins`
FOR TABLES
WHEN has_tag_value('classification', 'unverified');
```

To protect sensitive data after it has been classified, define a column mask policy that takes effect when the `classification : unverified` tag is no longer present:

```sql
CREATE FUNCTION catalog.schema.mask_pii(val STRING)
RETURNS STRING
RETURN '***';

CREATE POLICY mask_reviewed_pii
ON CATALOG my_catalog
COLUMN MASK catalog.schema.mask_pii
TO `account users`
EXCEPT `data_admins`
FOR TABLES
WHEN NOT has_tag_value('classification', 'unverified')
MATCH COLUMNS (has_tag_value('pii', 'name') OR has_tag_value('pii', 'address')) AS m
ON COLUMN m;
```

## Partial reveal without regex

Reveal part of a sensitive value using string operations instead of regex. Regex-based masking scans the entire value for every row, which is expensive on large text fields (see [Avoid regex masking on large text fields](<../performance/_index.md>)).

```sql
CREATE FUNCTION mask_ssn(ssn STRING, show_last INT) RETURNS STRING
DETERMINISTIC
  RETURN CONCAT('***-**-', RIGHT(ssn, show_last));
```
