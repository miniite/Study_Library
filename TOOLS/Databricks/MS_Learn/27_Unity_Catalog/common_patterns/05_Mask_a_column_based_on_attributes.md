---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/common_patterns/05_Mask_a_column_based_on_attributes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Common patterns for row filtering and column masking - Mask a column based on attributes of the querying user

[← Consistent hashing (deterministic pseudonymization)](<04_Consistent_hashing_deterministic_p.md>) · [Restrict access for external agents acting on behalf of a user →](<06_Restrict_access_for_external_agent.md>) · section 5/8 of [Common patterns for row filtering and column masking](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Common patterns for ABAC row filtering and column masking: type-safe masks, VARIANT for multi-type masking, fallback rules, and UDF examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Identity attributes in ABAC policies are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use them, an account admin must:

- Enable the **Identity Attributes in ABAC Policies** preview from the account console **Previews** page. See  [Manage account-level previews](<../../25_Administration/manage_previews.md#account>).
- Configure identity attribute provisioning for the account. See [Identity attributes](<../../25_Administration/identity_attributes.md>).

A column mask policy can use the querying user’s identity attributes to mask sensitive data without requiring dedicated groups. For example, it can keep data unmasked for users with `department = HR` and mask it for everyone else.

These patterns require identity attributes provisioned to your users from your identity provider, and the functions behave differently from tag-only conditions in ways that affect how you write the policy. Before you use them, review [Identity attribute functions](<../core_concepts/_index.md>) and [identity attributes](<../../25_Administration/identity_attributes.md>).

Important

The functions resolve to `false` when the user has no value for the attribute or when the attribute key does not exist. Write the condition so that this `false` result restricts access rather than grants it. Negate the match with `NOT` so that the mask applies unless the attribute matches. For example, `WHEN NOT has_identity_attribute_value('department', 'HR')` masks the column for everyone except users whose department is `HR`, and because a missing value is also `false`, users with no department attribute are masked too. Avoid the reverse: a condition that masks only when the attribute matches leaves users who have no value for the attribute unmasked.

For evaluation behavior, see [Identity attribute conditions](<../policy_evaluation/_index.md>). For limitations, see [Identity attributes in policy conditions](<../requirements_2c7fc2/_index.md>).

### Match a fixed value

Mask `ssn` for everyone whose department is not `HR`:

```sql
CREATE FUNCTION hr_catalog.people.mask_ssn(s STRING) RETURNS STRING RETURN '***-**-****';

CREATE OR REPLACE POLICY mask_ssn_non_hr
ON SCHEMA hr_catalog.people
COLUMN MASK hr_catalog.people.mask_ssn
TO `account users`
FOR TABLES
WHEN NOT has_identity_attribute_value('department', 'HR')
MATCH COLUMNS has_tag_value('pii', 'ssn') AS ssn_col
ON COLUMN ssn_col;
```

In this example, a user whose department is `HR` sees real values. A user in any other department, and a user with no department attribute, both see the mask.

### Match against a governed tag

The previous example names a specific attribute value (`HR`) in the policy, so covering several departments would mean writing a separate policy for each one. To cover all departments with a single policy, tag each table with the department that owns it, then compare the querying user's `department` attribute against that tag. The column is revealed only when the user's department matches the table's `dept_tag` value:

```sql
CREATE FUNCTION prod.sales.mask_ssn(s STRING) RETURNS STRING RETURN '***-**-****';

CREATE OR REPLACE POLICY mask_unless_dept_matches
ON SCHEMA prod.sales
COLUMN MASK prod.sales.mask_ssn
TO `account users`
FOR TABLES
WHEN NOT has_identity_attribute_tag_match('department', 'dept_tag')
MATCH COLUMNS has_tag_value('pii', 'ssn') AS ssn_col
ON COLUMN ssn_col;
```

Attribute keys and values are both case-sensitive, and values are compared exactly: `Finance` and `finance` do not match.
