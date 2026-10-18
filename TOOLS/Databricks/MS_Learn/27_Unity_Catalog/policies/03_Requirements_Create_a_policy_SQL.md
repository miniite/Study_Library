---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policies/03_Requirements_Create_a_policy_SQL"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage row filter and column mask policies - Requirements + Create a policy - SQL

[← Requirements + Create a policy - Catalog Explorer](<02_Requirements_Create_a_policy_Catal.md>) · [Requirements + Create a policy - Python SDK →](<04_Requirements_Create_a_policy_Pytho.md>) · section 3/10 of [Create and manage row filter and column mask policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Create, edit, view, and delete ABAC row filter and column mask policies in Unity Catalog using Catalog Explorer, SQL, and REST APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For complete documentation, see [CREATE POLICY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-policy).

```sql
CREATE [OR REPLACE] POLICY policy_name
ON { METASTORE | CATALOG catalog_name | SCHEMA schema_name | TABLE table_name }
[COMMENT description]
{ row_filter_body | column_mask_body }
```

Row filter body:

```sql
ROW FILTER function_name
TO principal [, ...]
[EXCEPT principal [, ...]]
FOR TABLES
[WHEN condition]
[MATCH COLUMNS condition [[AS] alias] [, ...]]
[USING COLUMNS (function_arg [, ...])]
```

Column mask body:

```sql
COLUMN MASK function_name
TO principal [, ...]
[EXCEPT principal [, ...]]
FOR TABLES
[WHEN condition]
[MATCH COLUMNS condition [[AS] alias] [, ...]]
ON COLUMN alias
[USING COLUMNS (function_arg [, ...])]
```

Parameters:

- `policy_name`: A name for the policy. Must be unique among all policies defined on the same securable object.
- `ON { METASTORE | CATALOG | SCHEMA | TABLE }`: The scope where the policy is attached. The policy evaluates against all tables, including views, that are descendants of this securable object. Use `ON METASTORE` to apply the policy across every catalog in the metastore. `ON METASTORE` takes no name and targets the metastore you are currently operating in. See [Metastore-level ABAC policies (Beta)](<../metastore_policies/_index.md>).
- `function_name`: The fully qualified name of the UDF that implements the filtering or masking logic.
- `TO principal [, ...]`: The users, groups, or service principals the policy applies to.
- `EXCEPT principal [, ...]`: Principals exempt from the policy. Exempt principals are not subject to filtering or masking.
- `FOR TABLES`: Specifies that the policy targets tables, including views. Because Unity Catalog considers views as tables, use `ON TABLE view_name` to target a specific view. There is no separate `FOR VIEWS` or `ON VIEW` syntax. Applying policies to views is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).
- `WHEN condition`: A boolean expression that determines which tables the policy applies to, based on their tags. Uses built-in functions `has_tag('tag_name')` and `has_tag_value('tag_name', 'tag_value')`. If omitted, defaults to `TRUE` (applies to all tables in scope).
- `MATCH COLUMNS condition [[AS] alias] [, ...]`: Column conditions that identify which columns the policy targets. Each condition is a boolean expression built from `has_tag('tag_name')` and `has_tag_value('tag_name', 'tag_value')`, optionally combined with `AND`, `OR`, and `NOT`. Each condition can be assigned an alias for use in `ON COLUMN` and `USING COLUMNS`. A row filter policy can include up to six `MATCH COLUMNS` expressions, and a column mask policy can include up to three. All expressions must match for the policy to apply.
- `ON COLUMN alias`: For column mask policies, specifies the matched column to mask, referenced by its alias from `MATCH COLUMNS`.
- `USING COLUMNS (function_arg [, ...])`: Arguments passed to the UDF. Each argument can be an alias from `MATCH COLUMNS` or a constant literal.

Example: column mask policy. Mask all columns tagged with `pii:ssn` in the `prod.customers` schema, showing only the last 4 characters. The policy applies to `us_analysts` except `admins`.

```sql
CREATE FUNCTION ssn_to_last_nr (ssn STRING, nr INT) RETURNS STRING
  RETURN right(ssn, nr);

CREATE POLICY mask_ssn
ON SCHEMA prod.customers
COLUMN MASK ssn_to_last_nr
TO us_analysts EXCEPT admins
FOR TABLES
MATCH COLUMNS has_tag_value('pii', 'ssn') AS ssn
ON COLUMN ssn
USING COLUMNS (4);
```

Example: row filter policy. Exclude rows with European customers from tables tagged with `sensitivity:high` in the `prod.customers` schema. The policy applies to `us_analysts` and filters rows based on a `geo_region` column.

```sql
CREATE FUNCTION non_eu_region (geo_region STRING) RETURNS BOOLEAN
  RETURN geo_region <> 'eu';

CREATE POLICY hide_eu_customers
ON SCHEMA prod.customers
COMMENT 'Exclude rows with European customers from sensitive tables'
ROW FILTER non_eu_region
TO us_analysts
FOR TABLES
WHEN has_tag_value('sensitivity', 'high')
MATCH COLUMNS has_tag('geo_region') AS region
USING COLUMNS (region);
```
