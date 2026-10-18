---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/core_concepts/04_Policies_Policy_types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for attribute-based access control (ABAC) - Policies - Policy types

[← Policies](<03_Policies.md>) · [Policies - Conditions and built-in functions →](<05_Policies_Conditions_and_built_in_f.md>) · section 4/11 of [Core concepts for attribute-based access control (ABAC)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Learn ABAC core concepts: governed tags, policies, UDFs, policy scope, tag inheritance, separation of duties, and benefits in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

ABAC supports four policy types: row filter policies, column mask policies, GRANT policies, and DENY policies (Beta). Row filter and column mask policies require [UDFs](<../../23_Developers/unity_catalog/_index.md>) to implement the filtering or masking logic. GRANT and DENY policies don't use UDFs, and instead grant or deny privileges when their tag-based condition matches the target object's attributes.

#### Row filter policies

Row filter policies restrict which rows a user can see in a table based on values in columns identified by tags that match the [Conditions and built-in functions](#conditions-and-built-in-functions). The policy references a UDF that evaluates each row. Rows where the function returns `FALSE` are excluded from query results. Arguments are passed to the UDF through the `USING COLUMNS` clause.

*Example use case:* For a sales catalog, ensure the EMEA team sees only EMEA sale records across all tables that have a column tagged `region`.

```sql
CREATE FUNCTION filter_by_region(region STRING, allowed STRING) RETURNS BOOLEAN
    RETURN region = allowed;

CREATE POLICY regional_access_emea
ON CATALOG sales
ROW FILTER filter_by_region
TO `emea team`
FOR TABLES
MATCH COLUMNS has_tag('region') AS rgn
USING COLUMNS (rgn, 'EMEA');
```

#### Column mask policies

Column mask policies control what values a user sees for specific columns identified by tags that match the [Conditions and built-in functions](#conditions-and-built-in-functions). The policy references a UDF that takes the column value as input and returns the original value or a masked version. The masked column value is bound automatically as the first argument from the `ON COLUMN` clause, and additional arguments can be passed through `USING COLUMNS`. The return type must match or be castable to the column's data type.

*Example use case:* Mask SSN columns tagged with `pii : ssn` so that users see `***-**-XXXX` (last four digits only) unless they are in a compliance group exempt from the policy.

```sql
CREATE FUNCTION mask_ssn(ssn STRING, show_last INT) RETURNS STRING
    RETURN CONCAT('***-**-', RIGHT(ssn, show_last));

CREATE POLICY mask_ssn_columns
ON CATALOG hr_catalog
COLUMN MASK mask_ssn
TO `account users` EXCEPT `compliance team`
FOR TABLES
MATCH COLUMNS has_tag_value('pii', 'ssn') AS ssn_col
ON COLUMN ssn_col
USING COLUMNS (4);
```

The `USING COLUMNS` clause passes arguments to the UDF. It accepts aliases for columns that match a tag-based expression, or constant values (quoted strings, numeric literals, boolean values (`TRUE`/`FALSE`), or `NULL`), supplied in the order the function expects them. It also accepts [tag introspection functions](#tag-introspection-functions), which extract a tag's value at query time and pass it to the UDF. For column mask policies, these are additional arguments beyond the masked column (which is bound automatically from `ON COLUMN`). This allows a single UDF to be reused across policies with different parameters.

SQL UDFs are recommended for better performance. Python UDFs registered in Unity Catalog are also supported, though the query optimizer cannot inline or optimize them the way it can SQL UDFs. See [Performance considerations](<../performance/_index.md>) for guidance on UDF language selection.

#### GRANT policies

GRANT policies dynamically grant a Unity Catalog privilege when their tag-based condition matches a securable object's tags. Each time a user attempts to access a securable object, Unity Catalog identifies all GRANT policies whose scope covers the object, checks whether the user is in the `TO` list and not in the `EXCEPT` list, and evaluates the policy's `WHEN` condition against the tags on the securable, including inherited tags. If the policy applies, Unity Catalog grants the privilege. GRANT policies use the same [evaluation model](<../policy_evaluation/_index.md>) as row filter and column mask policies, except they do not use UDFs. The condition is expressed inline in the policy definition.

The effective privileges on an object are the union of direct grants and any applicable GRANT policies. A principal has the privilege if a GRANT policy in scope applies to that principal or a direct `GRANT` of the same privilege applies. GRANT policies only add access. They cannot revoke access that was granted directly.

#### DENY policies (Beta)

Important

DENY policies are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types), currently scoped to the `MANAGE ACCESS CONTROL` privilege. See [ABAC DENY policies (Beta)](<../deny_policies/_index.md>) for syntax, examples, and Beta limitations.

DENY policies explicitly deny a Unity Catalog privilege to principals on the securable objects in their scope, and always take precedence over any grant of the same privilege, whether direct, inherited, or held through object ownership. Like GRANT policies, DENY policies are attached at the catalog or schema level, use tag-based conditions, and do not use UDFs. When multiple DENY policies apply to the same principal, their effects are combined, and no grant can override an active DENY. See [ABAC DENY policies (Beta)](<../deny_policies/_index.md>).
