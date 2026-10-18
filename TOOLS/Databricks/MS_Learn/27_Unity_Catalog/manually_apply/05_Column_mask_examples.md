---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/manually_apply/05_Column_mask_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manually apply row filters and column masks - Column mask examples

[← Apply a column mask](<04_Apply_a_column_mask.md>) · [Use mapping tables to create an access-control list →](<06_Use_mapping_tables_to_create_an_ac.md>) · section 5/7 of [Manually apply row filters and column masks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Apply row filters and column masks using mapping tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this example, you create a user-defined function that masks the `ssn` column so that only users who are members of the `HumanResourceDept` group can view values in that column.

```sql
CREATE FUNCTION ssn_mask(ssn STRING)
  RETURN CASE WHEN is_account_group_member('HumanResourceDept') THEN ssn ELSE '***-**-****' END;
```

Apply the new function to a table as a column mask. You can add the column mask when you create the table or later.

```sql
--Create the `users` table and apply the column mask in a single step:

CREATE TABLE users (
  name STRING,
  ssn STRING MASK ssn_mask);
```

```sql
--Create the `users` table and apply the column mask after:

CREATE TABLE users
  (name STRING, ssn STRING);

ALTER TABLE users ALTER COLUMN ssn SET MASK ssn_mask;
```

Queries on that table now return masked `ssn` column values when the querying user is not a member of the `HumanResourceDept` group:

```sql
SELECT * FROM users;
```

The query returns the masked `ssn` value:

```Output
  James  ***-**-****
```

To disable the column mask so that queries return the original values in the `ssn` column:

```sql
ALTER TABLE users ALTER COLUMN ssn DROP MASK;
```

### Column mask with Python UDF

To use Python or Scala logic in a column mask, you must create a Python or Scala UDF, and then wrap it in a SQL UDF. The SQL wrapper function is what you apply as the column mask.

This example creates a Python UDF to mask email addresses, then wraps it in a SQL UDF:

```sql
-- Step 1: Create the Python UDF with masking logic
CREATE OR REPLACE FUNCTION email_mask_python(email STRING)
RETURNS STRING
LANGUAGE PYTHON
DETERMINISTIC
AS $$
import re
return re.sub(r'^[^@]+', lambda m: '*' * len(m.group()), email)
$$;

-- Step 2: Create a SQL wrapper function that calls the Python UDF
CREATE OR REPLACE FUNCTION email_mask_sql(email STRING)
RETURN email_mask_python(email);
```

Mark the Python UDF `DETERMINISTIC` where possible, as in this example. It improves performance and lets query filters run before the mask. See [Use deterministic, error-safe expressions](<../performance/_index.md>).

Then, apply the SQL wrapper as the column mask to your table:

```sql
-- Create the `contacts` table and apply the SQL wrapper as the column mask
CREATE TABLE contacts (
  name STRING,
  email STRING MASK email_mask_sql);
```

Important

You must apply the SQL wrapper function (`email_mask_sql`) as the column mask, not the Python UDF directly. If you try to use the Python UDF (`email_mask_python`) directly as a column mask, you will receive a `[ROUTINE_NOT_FOUND]` error.

### Column mask with additional columns (`USING COLUMNS`)

Use the `USING COLUMNS` clause when a masking function must reference static parameters or other columns in the table. `USING COLUMNS` enables conditional masking based on values beyond the column being masked.

The `USING COLUMNS` clause provides additional arguments to the masking function:

- The first parameter of the masking function always maps to the masked column itself.
- Supply additional parameters using `USING COLUMNS` with static values or column names from the same table.

The following example creates a column mask that redacts addresses differently based on the value in another column (`country`). The function takes an additional parameter that specifies the group. Only members of the resulting country-group pair can view addresses for that country.

```sql
-- Create a masking function that accepts two parameters:
-- 1. address (the masked column)
-- 2. country (an additional column used for conditional logic)
-- 3. group_suffix (group the user belongs to)
CREATE FUNCTION mask_address_by_country(address STRING, country STRING, group_suffix STRING DEFAULT '_address_viewers')
RETURN IF(
  is_account_group_member(country || group_suffix),
  address,
  'REDACTED'
);

-- Create a table and apply the mask using USING COLUMNS to pass the country column
CREATE TABLE customers (
  name STRING,
  address STRING MASK mask_address_by_country USING COLUMNS (country, '_address_viewers'),
  country STRING
);

-- Insert sample data
INSERT INTO customers VALUES
  ('Alice', '123 Main St, New York', 'US'),
  ('Bob', '456 High St, London', 'UK'),
  ('Charlie', '789 Rue de Rivoli, Paris', 'FR');
```

Query results depend on group membership. If the user is a member of `US_address_viewers`, they can see US addresses but not others:

```sql
-- As a member of 'US_address_viewers' group
SELECT * FROM customers;
```

The query returns US addresses in full and masks the rest:

```Output
  Alice    | 123 Main St, New York | US
  Bob      | REDACTED              | UK
  Charlie  | REDACTED              | FR
```

You can also apply the mask to an existing table:

```sql
-- Apply mask to existing column
ALTER TABLE customers
  ALTER COLUMN address
  SET MASK mask_address_by_country USING COLUMNS (country, '_address_viewers');
```

### Column mask for nested `STRUCT` fields

You can apply column masks to nested `STRUCT` columns to selectively mask specific fields within the structure while preserving other fields. This is useful when a `STRUCT` contains both public and sensitive data, and you want to apply different access controls to individual fields based on user attributes.

To mask nested fields, create a masking function that reconstructs the STRUCT using `named_struct()`, replacing sensitive field values conditionally while keeping other fields intact.

This example creates a masking function for a STRUCT column that contains both a public `value` field and a sensitive `secret` field. The masking function uses `is_account_group_member()` to determine whether to show the full data or mask the sensitive field.

```sql
-- Create a masking function for nested STRUCT fields
CREATE FUNCTION mask_nested_field(data STRUCT<value: STRING, secret: STRING>)
RETURN IF(
  is_account_group_member('privileged_users'),
  data,
  named_struct('value', data.value, 'secret', 'REDACTED')
);
```

Apply the masking function when creating a table with a STRUCT column:

```sql
-- Create a table with a masked STRUCT column
CREATE TABLE sensitive_data (
  id INT,
  nested_column STRUCT<value: STRING, secret: STRING>
    MASK mask_nested_field
);

-- Insert sample data
INSERT INTO sensitive_data VALUES
  (1, named_struct('value', 'public_info', 'secret', 'private_info')),
  (2, named_struct('value', 'general_data', 'secret', 'confidential_data'));
```

Query the table to test the masking. Results vary based on group membership. If the user isn't a member of `privileged_users`, the secret is redacted:

```sql
-- As a non-member of 'privileged_users'
SELECT * FROM sensitive_data;
```

The query returns the `secret` field redacted:

```Output
  1  {"value":"public_info","secret":"REDACTED"}
  2  {"value":"general_data","secret":"REDACTED"}
```

You can also apply the mask to an existing table:

```sql
-- Apply mask to existing STRUCT column
ALTER TABLE sensitive_data
  ALTER COLUMN nested_column
  SET MASK mask_nested_field;
```

Important

The masking function should return a value with the same STRUCT type as the masked column. This helps avoid confusing schema mismatches that can occur during `INSERT`, `MERGE`, and `UPDATE` operations. In this example, the function returns `STRUCT<value: STRING, secret: STRING>` to match the column type.
