---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tutorial_sql/02_Step_2_Create_the_customers_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial-sql"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Configure ABAC with SQL - Step 2: Create the customers table

[← Prerequisites + Step 1: Create governed tags](<01_Prerequisites_Step_1_Create_govern.md>) · [Extend: Conditional email masking →](<03_Extend_Conditional_email_masking.md>) · section 2/4 of [Tutorial: Configure ABAC with SQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Create ABAC row filter, column mask, and conditional email masking policies in Unity Catalog using SQL DDL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial-sql](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a catalog, schema, and table with customer profiles. The `has_consent` column is used later for conditional email masking. Customers who have given consent (`TRUE`) have their full email shown.

Run the following commands in a notebook attached to compute on Databricks Runtime 16.4 or above:

```sql
-- Create catalog (if not already exists)
CREATE CATALOG IF NOT EXISTS abac_tutorial;
USE CATALOG abac_tutorial;

-- Create schema
CREATE SCHEMA IF NOT EXISTS customers;
USE SCHEMA customers;
```

```sql
CREATE OR REPLACE TABLE profiles (
    first_name STRING,
    last_name STRING,
    email STRING,
    phone_number STRING,
    home_address STRING,
    ssn_number STRING,
    has_consent BOOLEAN
);
```

```sql
INSERT INTO profiles (first_name, last_name, email, phone_number, home_address, ssn_number, has_consent)
VALUES
('John', 'Doe', 'john.doe@example.com', '123-456-7890', '123 Main St, NY', '123-45-6789', TRUE),
('Jane', 'Smith', 'jane.smith@example.com', '234-567-8901', '456 Oak St, CA', '234-56-7890', FALSE),
('Alice', 'Johnson', 'alice.j@example.com', '345-678-9012', '789 Pine St, TX', '345-67-8901', TRUE),
('Bob', 'Brown', 'bob.brown@example.com', '456-789-0123', '321 Maple St, FL', '456-78-9012', FALSE),
('Charlie', 'Davis', 'charlie.d@example.com', '567-890-1234', '654 Cedar St, IL', '567-89-0123', TRUE),
('Emily', 'White', 'emily.w@example.com', '678-901-2345', '987 Birch St, WA', '678-90-1234', FALSE),
('Frank', 'Miller', 'frank.m@example.com', '789-012-3456', '741 Spruce St, WA', '789-01-2345', TRUE),
('Grace', 'Wilson', 'grace.w@example.com', '890-123-4567', '852 Elm St, NV', '890-12-3456', TRUE),
('Hank', 'Moore', 'hank.moore@example.com', '901-234-5678', '963 Walnut St, CO', '901-23-4567', FALSE),
('Ivy', 'Taylor', 'ivy.taylor@example.com', '012-345-6789', '159 Aspen St, AZ', '012-34-5678', TRUE),
('Liam', 'Connor', 'liam.c@example.com', '111-222-3333', '12 Abbey Street, Dublin, Ireland EU', '111-22-3333', TRUE),
('Sophie', 'Dubois', 'sophie.d@example.com', '222-333-4444', '45 Rue de Rivoli, Paris, France Europe', '222-33-4444', FALSE),
('Hans', 'Müller', 'hans.m@example.com', '333-444-5555', '78 Berliner Str., Berlin, Germany E.U.', '333-44-5555', TRUE),
('Elena', 'Rossi', 'elena.r@example.com', '444-555-6666', '23 Via Roma, Milan, Italy Europe', '444-55-6666', FALSE),
('Johan', 'Andersson', 'johan.a@example.com', '555-666-7777', '56 Drottninggatan, Stockholm, Sweden EU', '555-66-7777', TRUE);
```

## Step 3: Add governed tags to columns

Tag the `ssn_number`, `home_address`, and `email` columns with the `pii` governed tag. ABAC policies match columns by tag, not by name.

The `has_consent` column is tagged with the `consent` governed tag. This is required for the consent-aware masking policy in [Step 11](#step-11-create-the-conditional-email-masking-policy), which passes `has_consent` to the UDF via `USING COLUMNS`.

```sql
ALTER TABLE abac_tutorial.customers.profiles
ALTER COLUMN ssn_number
SET TAGS ('pii' = 'ssn');

ALTER TABLE abac_tutorial.customers.profiles
ALTER COLUMN home_address
SET TAGS ('pii' = 'address');

ALTER TABLE abac_tutorial.customers.profiles
ALTER COLUMN email
SET TAGS ('pii' = 'email');

ALTER TABLE abac_tutorial.customers.profiles
ALTER COLUMN has_consent
SET TAGS ('consent' = '');
```

## Step 4: Create a UDF to detect EU addresses

This UDF is passed the value of every column tagged `pii = address` and returns:

- `FALSE` if the address contains `EU`, `E.U.`, or `Europe` — the row is hidden.
- `TRUE` otherwise — the row is shown.

```sql
CREATE OR REPLACE FUNCTION is_not_eu_address(address STRING)
RETURNS BOOLEAN
RETURN (
    SELECT CASE
        WHEN LOWER(address) LIKE '%eu%'
          OR LOWER(address) LIKE '%e.u.%'
          OR LOWER(address) LIKE '%europe%'
        THEN FALSE
        ELSE TRUE
    END
);
```

Note

This is a simplified check for demonstration purposes. In production, use a more robust method such as a country code column or a lookup table to determine region.

## Step 5: Create a row filter policy

To create a policy, you must have `MANAGE` on the object or ownership of the object. To add a UDF to a policy, you must have `EXECUTE` on the UDF.

```sql
CREATE POLICY hide_eu_customers
ON SCHEMA abac_tutorial.customers
ROW FILTER is_not_eu_address
TO `account users`
FOR TABLES
MATCH COLUMNS has_tag_value('pii', 'address') AS addr_col
USING COLUMNS (addr_col);
```

You can also create policies through the Catalog Explorer UI. See [Create and manage row filter and column mask policies](<../policies/_index.md>) for details.

## Step 6: Test the row filter

Run the following query to verify that the row filter policy is working.

```sql
SELECT * FROM abac_tutorial.customers.profiles;
```

Only the 10 non-EU resident rows are returned. The five EU customers (Liam, Sophie, Hans, Elena, and Johan) are hidden.

## Step 7: Create a UDF to mask SSNs

This UDF returns a fully-redacted placeholder for any SSN value passed to it.

```sql
CREATE OR REPLACE FUNCTION redact_ssn(ssn STRING)
RETURNS STRING
RETURN '***-**-****';
```

## Step 8: Create a column mask policy

Create a policy that targets all columns tagged `pii = ssn` and applies the `redact_ssn` function to each.

```sql
CREATE POLICY redact_ssn_policy
ON SCHEMA abac_tutorial.customers
COLUMN MASK redact_ssn
TO `account users`
FOR TABLES
MATCH COLUMNS has_tag_value('pii', 'ssn') AS ssn_col
ON COLUMN ssn_col;
```

## Step 9: Test the column mask

Run the following query to verify that both the row filter and column mask are active.

```sql
SELECT * FROM abac_tutorial.customers.profiles;
```

SSNs now return as `***-**-****`. Only non-EU residents are returned because the row filter is also active.
