---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/core_concepts/09_Policies_Tag_introspection_functio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for attribute-based access control (ABAC) - Policies - Tag introspection functions

[← Policies - User-defined functions (UDFs)](<08_Policies_User_defined_functions_UD.md>) · [Separation of duties and permissions →](<10_Separation_of_duties_and_permissio.md>) · section 9/11 of [Core concepts for attribute-based access control (ABAC)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Learn ABAC core concepts: governed tags, policies, UDFs, policy scope, tag inheritance, separation of duties, and benefits in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tag introspection functions extract the value of a governed tag and pass it to a UDF through the `USING COLUMNS` clause. Because the UDF receives the tag value as an argument, a single policy and UDF can handle multiple tag values, rather than requiring a separate policy for each tag value. These functions are available only for row filter and column mask policies, because GRANT policies do not use UDFs.

Creating a policy that uses these functions requires Databricks Runtime 18 LTS or above. This requirement applies only to policy creation, not to querying the governed tables.

Note

Databricks Runtime 18 is newer than Databricks Runtime 18.0, 18.1, and 18.2. Features that would previously have shipped as a later numbered version now ship as dated updates to Databricks Runtime 18 instead. For details, see [About unified release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/18#unified-format).

At query time, Unity Catalog evaluates these functions against the tags on the table or columns the policy matches: `get_tag_value()` reads from the table that satisfies the `WHEN` condition, and `get_column_tag_value()` reads from the columns identified by `MATCH COLUMNS`. They can appear only in the `USING COLUMNS` clause, not in `WHEN` or `MATCH COLUMNS` conditions.

| Function | Context | Description |
| --- | --- | --- |
| `get_tag_value('tag_key')` | Tables | Returns the value of the specified tag applied to the table being accessed, or inherited from its parent schema or catalog. Returns `NULL` if the tag is not applied to the table or any ancestor, or if it has no value. |
| `get_column_tag_value(column_alias, 'tag_key')` | Columns | Returns the value of the specified tag applied directly to a matched column. Unlike `get_tag_value()`, this function does not consult tags on the parent table, because column tags do not inherit. The first argument is an alias defined in the `MATCH COLUMNS` clause. Returns `NULL` if the tag is not applied to the column or has no value. |

Both functions take the tag key as a string literal. The tag must be a governed tag, and `get_column_tag_value()` must reference an alias that exists in the policy's `MATCH COLUMNS` clause. If the tag is not governed or the alias is not valid, policy creation fails. If a referenced tag is no longer governed when a query runs, queries against the policy's target tables fail at runtime.

#### Example: One policy for all PII types

Without tag introspection, masking each type of personally identifiable information (email, SSN, phone) requires a separate policy and UDF for each tag value. With `get_column_tag_value()`, a single policy passes the matched column's `pii` tag value to one UDF. The UDF branches on that value:

```sql
CREATE FUNCTION mask_pii(col STRING, pii_type STRING)
RETURNS STRING
RETURN CASE
  WHEN pii_type = 'email' THEN regexp_replace(col, '(^[^@]+)', '***')
  WHEN pii_type = 'ssn' THEN '***-**-' || right(col, 4)
  WHEN pii_type = 'phone' THEN '***-***-' || right(col, 4)
  ELSE col
END;

CREATE POLICY mask_all_pii
ON CATALOG main
COLUMN MASK mask_pii
TO `account users`
FOR TABLES
MATCH COLUMNS has_tag('pii') AS col
ON COLUMN col
USING COLUMNS (get_column_tag_value(col, 'pii'));
```

For each masked column, `get_column_tag_value(col, 'pii')` resolves to that column's `pii` tag value (`email`, `ssn`, `phone`, etc.), and `mask_pii` applies the matching transformation. A new tag value only requires a new branch in the UDF, not a new policy.
