---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/mapping_tables/08_Step_9_Update_access_dynamically"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use mapping tables for dynamic access control - Step 9: Update access dynamically

[← Step 8: Verify the results](<07_Step_8_Verify_the_results.md>) · [overview ↑](<_index.md>) · section 8/8 of [Use mapping tables for dynamic access control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Tutorial: use a mapping table to implement dynamic row-level and column-level access control without managing groups or rewriting ABAC policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/mapping-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The key benefit of the mapping table approach is that you can change access by updating rows in the table. You don't need to update policies, UDFs, or group memberships.

### Reassign to a different department

Change your department from `engineering` to `sales`. Order #2 (Beta Inc) is a `confidential` sales order, so its PII is fully redacted even with `masked` clearance.

```sql
UPDATE abac_tutorial.mapping_demo.user_access
SET department = 'sales'
WHERE user_email = current_user();
```

Run the following query to verify. You should see order #2 with `***REDACTED***` PII.

```sql
SELECT * FROM abac_tutorial.mapping_demo.orders;
```

Revert the change:

```sql
UPDATE abac_tutorial.mapping_demo.user_access
SET department = 'engineering'
WHERE user_email = current_user();
```

### Upgrade PII clearance

Change your clearance from `masked` to `full`. For standard-priority rows, you now see the actual PII values.

```sql
UPDATE abac_tutorial.mapping_demo.user_access
SET pii_access = 'full'
WHERE user_email = current_user();
```

Run the following query to verify. Order #1 is `standard` priority, so with `full` clearance you should see `Acme Corp` and `orders@acme.com`.

```sql
SELECT * FROM abac_tutorial.mapping_demo.orders;
```

Revert the change:

```sql
UPDATE abac_tutorial.mapping_demo.user_access
SET pii_access = 'masked'
WHERE user_email = current_user();
```

### Grant access to an additional region

Insert a second row to grant access to EU engineering. No new groups or policies are required.

```sql
INSERT INTO abac_tutorial.mapping_demo.user_access
VALUES (current_user(), 'eu', 'engineering', 'masked', '2099-12-31');
```

Run the following query to verify. You should now see both order #1 (us\_east, engineering) and order #5 (eu, engineering), with PII partially masked.

```sql
SELECT * FROM abac_tutorial.mapping_demo.orders;
```

Remove the additional access:

```sql
DELETE FROM abac_tutorial.mapping_demo.user_access
WHERE user_email = current_user() AND region = 'eu';
```

### Expire access

Set your access entry to a past date. The row filter UDF checks `expires_on >= current_date()`, so expired entries are silently ignored and access is automatically revoked. This is useful for contractors, data sharing agreements with a fixed duration, or time-limited projects.

```sql
UPDATE abac_tutorial.mapping_demo.user_access
SET expires_on = current_date() - INTERVAL 1 DAY
WHERE user_email = current_user();
```

Run the following query to verify that you see no rows.

```sql
SELECT * FROM abac_tutorial.mapping_demo.orders;
```

Restore access with a future expiration date:

```sql
UPDATE abac_tutorial.mapping_demo.user_access
SET expires_on = '2099-12-31'
WHERE user_email = current_user();
```

Run the following query to verify that access is restored.

```sql
SELECT * FROM abac_tutorial.mapping_demo.orders;
```

## Summary

This tutorial demonstrated three patterns:

- **Mapping table pattern**: a single lookup table controls both row filtering and column masking. Access changes are made by updating rows, with no policy or group changes needed.
- **Conditional masking**: the mask UDF checks the `order_priority` column on each row to decide how to mask PII. Confidential rows are always fully redacted regardless of the user's clearance level, implemented by tagging `order_priority` and passing it to the UDF via `MATCH COLUMNS`.
- **Access expiration**: the mapping table includes an `expires_on` date. The row filter UDF checks this date against `current_date()`, so expired entries are silently ignored and access auto-revokes with no manual intervention.

## Clean up

To remove all objects created in this tutorial, run the following.

```sql
DROP POLICY user_access_filter ON SCHEMA abac_tutorial.mapping_demo;
DROP POLICY pii_mask_name ON SCHEMA abac_tutorial.mapping_demo;
DROP POLICY pii_mask_email ON SCHEMA abac_tutorial.mapping_demo;
DROP FUNCTION IF EXISTS abac_tutorial.mapping_demo.access_filter;
DROP FUNCTION IF EXISTS abac_tutorial.mapping_demo.pii_mask;
DROP TABLE IF EXISTS abac_tutorial.mapping_demo.orders;
DROP TABLE IF EXISTS abac_tutorial.mapping_demo.user_access;
DROP SCHEMA IF EXISTS abac_tutorial.mapping_demo CASCADE;
```

To remove the `region`, `department`, `pii`, and `priority` governed tags, use the Catalog Explorer UI.
