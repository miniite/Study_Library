---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/common_patterns/02_Masking_multiple_column_types_with"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Common patterns for row filtering and column masking - Masking multiple column types with a single function

[← Cast-compatible masking functions](<01_Cast_compatible_masking_functions.md>) · [Prevent access until sensitive columns are tagged →](<03_Prevent_access_until_sensitive_col.md>) · section 2/8 of [Common patterns for row filtering and column masking](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Common patterns for ABAC row filtering and column masking: type-safe masks, VARIANT for multi-type masking, fallback rules, and UDF examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A single masking UDF that accepts and returns a `VARIANT` can mask columns of many data types, which reduces the number of UDFs and policies you maintain. Azure Databricks casts the column value to `VARIANT` before the function runs, then casts the return value back to the column's type following ANSI SQL rules.

Inside the function, use [`schema_of_variant()`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/schema_of_variant) to inspect the value and branch on its type. In every branch, return a value that is castable to the target column's type.

### Mask multiple numeric types

The simplest `VARIANT` mask returns a single constant that Azure Databricks casts to each column's type. One policy using this function can mask `INT`, `DOUBLE`, and `DECIMAL` columns, without a separate function for each precision:

```sql
CREATE FUNCTION mask_numeric(val VARIANT)
RETURNS VARIANT
DETERMINISTIC
RETURN 0::VARIANT;
```

To vary the masked value by type, branch on `schema_of_variant()` and return an appropriate value for each:

```sql
CREATE FUNCTION flexible_mask(data VARIANT)
RETURNS VARIANT
RETURN CASE
  WHEN schema_of_variant(data) = 'BIGINT' THEN 0::VARIANT
  WHEN schema_of_variant(data) = 'DATE' THEN DATE'1970-01-01'::VARIANT
  WHEN schema_of_variant(data) = 'DOUBLE' THEN 0.00::VARIANT
  ELSE NULL::VARIANT
END;
```

Integer types widen to `BIGINT` in a `VARIANT`, so branch on `BIGINT` rather than `INT` or `TINYINT`.

### Mask STRUCT, ARRAY, and MAP columns

The `VARIANT` approach also masks complex-type columns, extending [the numeric example above](#mask-multiple-numeric-types) to nested data. A `STRUCT`, `ARRAY`, or `MAP` column reaches the function as a `VARIANT`, and Azure Databricks casts whatever the function returns back to the column's declared type. The returned value must have the same schema as the input, or the cast fails and the query errors.

Note

`STRUCT` columns are supported on Databricks Runtime 18.1 and above. `ARRAY` and `MAP` columns are supported on Databricks Runtime 19 and above. This casting works only within ABAC column mask and row filter policies, not in general SQL or table-level masks.

The following example function masks specific `STRUCT`, `ARRAY`, and `MAP` types. Add a `WHEN` branch for each schema you need to mask:

```sql
CREATE OR REPLACE FUNCTION generic_mask(val VARIANT)
RETURNS VARIANT
RETURN CASE
  -- STRUCT<id: INT, ssn: STRING>: keep id, redact ssn
  WHEN schema_of_variant(val) = 'OBJECT<id: BIGINT, ssn: STRING>' THEN
    to_variant_object(named_struct('id', val:id, 'ssn', 'xxx-xx-xxxx'))
  -- ARRAY<STRING>: return a single redacted element
  WHEN schema_of_variant(val) = 'ARRAY<STRING>' THEN
    to_variant_object(array('redacted'))
  -- MAP<STRING, STRING>: redact every value
  WHEN schema_of_variant(val) = 'OBJECT<key1: STRING, key2: STRING>' THEN
    to_variant_object(map('key1', 'redacted', 'key2', 'redacted'))
  ELSE NULL::VARIANT
END;
```

Each `WHEN` branch does two things, described in the following sections:

1. [Identify the VARIANT schema](#identify-the-variant-schema). Each `VARIANT` schema needs its own masking logic, so the function branches on the schema string that `schema_of_variant(val)` returns to apply the right redaction to each one.
2. [Rebuild the masked value](#rebuild-the-masked-value). Build a redacted value of the column's type and wrap it in `to_variant_object()` to return a `VARIANT`.

A value whose schema matches no branch falls through to `ELSE`.

#### Identify the VARIANT schema

Match against the value's `VARIANT` schema, not the column's declared type: casting to `VARIANT` normalizes the data, so the schema can differ from the column definition. The following examples show common cases:

| Column type | `schema_of_variant()` result | Notes |
| --- | --- | --- |
| `ARRAY<STRING>` | `ARRAY<STRING>` |  |
| `ARRAY<INT>` | `ARRAY<BIGINT>` | Integer types widen to `BIGINT`. |
| `STRUCT<id: INT, name: STRING>` | `OBJECT<id: BIGINT, name: STRING>` | `STRUCT` and `MAP` columns both become `OBJECT`. |
| `STRUCT<name: STRING, id: INT>` | `OBJECT<id: BIGINT, name: STRING>` | Fields are sorted alphabetically by key, not declaration order. |
| `ARRAY<STRUCT<id: INT, name: STRING>>` | `ARRAY<OBJECT<id: BIGINT, name: STRING>>` |  |
| `MAP<STRING, STRING>` holding `{a: 'x'}` | `OBJECT<a: STRING>` | Varies by row: each row's keys determine the schema. |
| `MAP<STRING, STRING>` holding `{a: 'x', b: 'y'}` | `OBJECT<a: STRING, b: STRING>` | A different row of the same column produces a different schema. |
| `MAP<STRING, STRING>` holding `{a: null}` | `OBJECT<a: VOID>` | A null value becomes `VOID`. |
| `MAP<STRING, STRUCT<id: INT, name: STRING>>` holding `{a: ...}` | `OBJECT<a: OBJECT<id: BIGINT, name: STRING>, ...>` |  |

#### Rebuild the masked value

For each schema you match, build a redacted value with the same structure, then wrap it in `to_variant_object()`:

- Use `named_struct()` to rebuild a `STRUCT`, keeping the fields you want and replacing the rest.
- Use `array()` to rebuild an `ARRAY`.
- Use `map()` to rebuild a `MAP` with redacted values.

Azure Databricks casts the returned `VARIANT` back to the column's declared type, so each rebuilt value must be castable to that type.

#### Test a VARIANT mask

Before you attach a function to a policy, you can test it in a plain query to confirm the masked output. The following function masks an `ARRAY<STRUCT<id: BIGINT, value: FLOAT>>` column and raises an error for any other schema:

```sql
CREATE OR REPLACE FUNCTION mask_points(v VARIANT)
RETURNS VARIANT
RETURN CASE
  WHEN schema_of_variant(v) = 'ARRAY<OBJECT<id: BIGINT, value: FLOAT>>' THEN
    to_variant_object(array(named_struct('id', 1, 'value', 2.1)))
  ELSE raise_error('Unexpected VARIANT schema: ' || schema_of_variant(v))
END;
```

Convert the column with `to_variant_object()`, apply the masking function, and use [`variant_get()`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/variant_get) to cast the masked `VARIANT` back to the column's type. This mirrors what the policy does at runtime:

```sql
SELECT variant_get(mask_points(to_variant_object(points)), '$', typeof(points)) AS masked
FROM my_catalog.my_schema.my_table;
```

#### Limitations

- A complex column that contains `CHAR`, `VARCHAR`, `GEOMETRY`, `GEOGRAPHY`, or `TIME` can't be masked with `VARIANT`.
- `MAP` keys must be `STRING`. Columns typed `MAP<INT, ...>`, `MAP<DATE, ...>`, and so on aren't converted.
