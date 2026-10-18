---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/core_concepts/05_Policies_Conditions_and_built_in_f"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for attribute-based access control (ABAC) - Policies - Conditions and built-in functions

[← Policies - Policy types](<04_Policies_Policy_types.md>) · [Policies - Identity attribute functions (Beta) →](<06_Policies_Identity_attribute_functi.md>) · section 5/11 of [Core concepts for attribute-based access control (ABAC)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - Learn ABAC core concepts: governed tags, policies, UDFs, policy scope, tag inheritance, separation of duties, and benefits in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Conditions are tag-based expressions that determine which tables and columns a policy targets within its scope.

- **Table conditions** (`WHEN` clause): Boolean expressions that match tables based on their tags. If omitted, defaults to `TRUE`, meaning the policy applies to all tables in scope.
- **Column conditions** (`MATCH COLUMNS` clause): One or more comma-separated boolean expressions that identify which columns the policy targets. Each expression can be a single built-in function like `has_tag('pii')`, or a combination using logical operators like `has_tag_value('pii', 'ssn') AND has_tag('sensitive')`. Each expression can be assigned an alias (specified after `AS`) that can be referenced in the `ON COLUMN` and `USING COLUMNS` clauses. A row filter policy can include up to six column expressions, and a column mask policy can include up to three. All expressions must match for the policy to apply.

Both clause types use the following built-in functions, evaluated by Unity Catalog against securable metadata:

| Function | Context | Description |
| --- | --- | --- |
| `has_tag('tag_key')` | Tables and columns | Returns true if the resource has the specified tag. In table conditions (`WHEN`), checks tags set directly on the table or inherited from a parent catalog or schema. In column conditions (`MATCH COLUMNS`), checks tags set directly on the column only — does not match table tags. |
| `has_tag_value('tag_key', 'tag_value')` | Tables and columns | Returns true if the resource has the specified tag with the specified value. Same context behavior as `has_tag()`. |

To match on the attributes of the user running the query instead of on resource tags, see [Identity attribute functions](#identity-attribute-functions).

To match on the context of a request, such as the calling application, see [Context attribute functions](#context-attribute-functions).

Tags don't propagate from tables to columns. Using `has_tag()` in a `MATCH COLUMNS` clause only matches column-level tags, not tags on the parent table or its ancestors.

Note

The `has_tag` and `has_tag_value` functions use snake\_case naming. The older camelCase forms (`hasTag`, `hasTagValue`) continue to work but aren't recommended. Azure Databricks plans to deprecate camelCase forms when creating new policies. Existing policies aren't affected.

*Example: using two column conditions.* A `customers` schema has tables with an email column tagged `pii : email` and a consent column tagged `consent_to_contact`. The policy masks email addresses unless the customer has consented to be contacted. It uses two column conditions:

1. `has_tag_value('pii', 'email')` identifies the column that contains email addresses (the column to mask).
2. `has_tag('consent_to_contact')` identifies the column that contains consent information (used by the UDF to decide whether to mask).

```sql
CREATE FUNCTION mask_email_by_consent(email STRING, consent BOOLEAN)
RETURNS STRING
RETURN CASE
  WHEN consent = true THEN email
  ELSE '****@****.***'
END;

CREATE POLICY mask_email_with_consent
ON SCHEMA customers
COLUMN MASK mask_email_by_consent
TO `account users`
FOR TABLES
MATCH COLUMNS has_tag_value('pii', 'email') AS m,
  has_tag('consent_to_contact') AS c
ON COLUMN m
USING COLUMNS (c);
```

This policy only applies to tables that have both a column tagged `pii : email` and a column tagged `consent_to_contact`. If a table does not have columns matching both conditions, the policy does not apply and the data is returned unmasked.
