---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/core_concepts/03_Policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for attribute-based access control (ABAC) - Policies

[← Governed tags](<02_Governed_tags.md>) · [Policies - Policy types →](<04_Policies_Policy_types.md>) · section 3/11 of [Core concepts for attribute-based access control (ABAC)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Learn ABAC core concepts: governed tags, policies, UDFs, policy scope, tag inheritance, separation of duties, and benefits in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Policies are attached to [securable objects](<../permissions_concepts/01_Securable_objects.md#securable-objects>) in Unity Catalog to define access control rules based on tag conditions. Below is an example:

```sql
CREATE FUNCTION mask_pii(val STRING) RETURNS STRING
    RETURN '***';

CREATE POLICY mask_pii_for_hr
ON CATALOG catalog_a
COLUMN MASK mask_pii
TO `account users` EXCEPT `HR admins`
FOR TABLES
WHEN has_tag('HR')
MATCH COLUMNS has_tag('PII') AS pii_col
ON COLUMN pii_col;
```

Each policy specifies:

- **Scope**: The securable object where the policy is attached, specified by the `ON` clause. Attaching a policy to a securable object means the policy conditions are evaluated for all objects of the type specified in the `FOR` clause, across that object and all of its descendants.
  - For row filter and column mask policies, supported policy scopes are `CATALOG`, `SCHEMA`, or `TABLE`. For GRANT policies, supported policy scopes are `CATALOG` and `SCHEMA`. You can also attach any policy type at the `METASTORE` level so it applies across every catalog in the metastore. See [Metastore-level ABAC policies (Beta)](<../metastore_policies/_index.md>).
  - Tables, including streaming tables, materialized views, and views (Beta), are the supported securable type for row filter and column mask policies, specified using the `FOR TABLES` clause. GRANT policies apply to models, model services, model provider services, MCP services, agent services (Beta), and skills (Beta), and use the `GRANT <privilege> FOR <securable_type>` clause. For the full list of supported securable types and privileges, see [Supported securable types and privileges](<../grant_policies/_index.md>).
  - A policy attached at the metastore evaluates against all securables of the type specified in the `FOR` clause across every catalog in the metastore. A policy attached at a catalog evaluates against all securables of that type within that catalog. A policy attached at a schema evaluates against all securables of that type within that schema. A policy attached at a table evaluates only against that table.

Note

Databricks recommends attaching policies at the highest applicable level, usually the catalog, to maximize governance efficiency. See [Best practices for ABAC policies](<../best_practices.md>).

- **Principals**: Who the policy applies to and who is exempt. The `TO` clause specifies the users, groups, or service principals subject to the policy. The optional `EXCEPT` clause excludes specific principals from this policy.
- **Actions**: Whether the policy applies a row filter, a column mask, or a privilege grant. Row filter and column mask policies use a [user-defined function (UDF)](#udfs) to implement the filtering or masking logic. GRANT policies do not use UDFs. See [Policy types](#policy-types).
- **Conditions**: Tag-based expressions that determine which tables or columns the policy targets. See [Conditions and built-in functions](#conditions-and-built-in-functions).

Policies are created and managed through the UI or programmatically with [SQL statements](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-ddl-create-policy), such as `CREATE POLICY`, `DROP POLICY`, `SHOW POLICIES`, or `DESCRIBE POLICY`, [REST APIs](https://docs.databricks.com/api/workspace/policies), [Databricks SDKs](https://databricks-sdk-py.readthedocs.io/en/stable/workspace/catalog/policies.html), or [Terraform](https://registry.terraform.io/providers/databricks/databricks/latest/docs/data-sources/policy_info). See [Create and manage ABAC policies](<../policies/_index.md>) for the full syntax and examples.
