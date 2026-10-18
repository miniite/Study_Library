---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/dynamic"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/views/dynamic"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a dynamic view

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/views/dynamic)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn what a dynamic view is on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/views/dynamic](https://learn.microsoft.com/en-us/azure/databricks/views/dynamic); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Unity Catalog, you can use dynamic views to configure fine-grained access control, including:

- Security at the level of columns or rows.
- Data masking.

Unity Catalog introduces the following functions, which allow you to dynamically limit which users can access a row, column, or record in a view:

- [`session_user()`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/session_user): Returns the current user's email address.
- `is_account_group_member()`: Returns `TRUE` if the current user is a member of a specific account-level group. Recommended for use in dynamic views against Unity Catalog data.
- `is_member()`: Returns `TRUE` if the current user is a member of a specific workspace-level group. This function is provided for compatibility with the existing Hive metastore. Avoid using it with views against Unity Catalog data, because it does not evaluate account-level group membership.

Azure Databricks recommends that you not grant users the ability to read the tables and views referenced in the view.

The following examples illustrate how to create dynamic views in Unity Catalog.

## Requirements

To create or read dynamic views, requirements are the same as [those for standard views](<create_views.md>), except for compute requirements. You must use one of the following compute resources:

- A SQL warehouse.
- Compute with standard access mode (formerly shared access mode).
- Compute with dedicated access mode (formerly single user access mode) on Databricks Runtime 15.4 LTS or above.

You cannot read dynamic views using dedicated compute on Databricks Runtime 15.3 or below.

To take advantage of the data filtering provided in Databricks Runtime 15.4 LTS and above, you must also verify that *your workspace is enabled for serverless compute*, because the data filtering functionality that supports dynamic views runs on serverless compute. You might therefore be charged for serverless compute resources when you use dedicated compute to read dynamic views. See [Fine-grained access control on dedicated compute](<../18_Compute/single_user_fgac/_index.md>).

## Column-level permissions

With a dynamic view, you can limit the columns a specific user or group can access. In the following example, only members of the `auditors` group can access email addresses from the `sales_raw` table. During query analysis, Apache Spark replaces the `CASE` statement with either the literal string `REDACTED` or the actual contents of the email address column. Other columns are returned as normal. This strategy has no negative impact on the query performance.

```sql
-- Alias the field 'email' to itself (as 'email') to prevent the
-- permission logic from showing up directly in the column name results.
CREATE VIEW sales_redacted AS
SELECT
  user_id,
  CASE WHEN
    is_account_group_member('auditors') THEN email
    ELSE 'REDACTED'
  END AS email,
  country,
  product,
  total
FROM sales_raw
```

## Row-level permissions

With a dynamic view, you can specify permissions down to the row or field level. In the following example, only members of the `managers` group can view transaction amounts when they exceed $1,000,000. Matching results are filtered out for other users.

```sql
CREATE VIEW sales_redacted AS
SELECT
  user_id,
  country,
  product,
  total
FROM sales_raw
WHERE
  CASE
    WHEN is_account_group_member('managers') THEN TRUE
    ELSE total <= 1000000
  END;
```

## Data masking

Because views in Unity Catalog use Spark SQL, you can implement advanced data masking by using more complex SQL expressions and regular expressions. In the following example, all users can analyze email domains, but only members of the `auditors` group can view a user's entire email address.

```sql
-- The regexp_extract function takes an email address such as
-- user.x.lastname@example.com and extracts 'example', allowing
-- analysts to query the domain name.

CREATE VIEW sales_redacted AS
SELECT
  user_id,
  region,
  CASE
    WHEN is_account_group_member('auditors') THEN email
    ELSE regexp_extract(email, '^.*@(.*)$', 1)
  END
  FROM sales_raw
```
