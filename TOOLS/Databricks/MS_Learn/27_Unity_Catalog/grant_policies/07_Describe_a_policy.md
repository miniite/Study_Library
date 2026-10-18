---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/grant_policies/07_Describe_a_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC GRANT policies - Describe a policy

[← Show policies](<06_Show_policies.md>) · [Best practices →](<08_Best_practices.md>) · section 7/9 of [ABAC GRANT policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Azure Databricks Unity Catalog ABAC GRANT policies dynamically grant privileges on supported securable types based on governed tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use [`DESCRIBE POLICY`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-policy) to view the details of a specific GRANT policy. Requires `READ METADATA` or `MANAGE` on the target securable object, or object ownership.

```sql
{ DESC | DESCRIBE } POLICY policy_name ON { METASTORE | CATALOG | SCHEMA } securable_name
```

The result shows the policy's properties as key-value pairs, including name, securable object type, securable object name, principals, privileges, and the `WHEN` condition.

Example:

```sql
DESCRIBE POLICY grant_anthropic_foundation_models ON SCHEMA system.ai;
```

| info\_name | info\_value |
| --- | --- |
| Name | grant\_anthropic\_foundation\_models |
| On Securable Type | SCHEMA |
| On Securable | system.ai |
| To Principals | data\_scientists |
| Except Principals | contractors |
| For Securable Type | MODEL |
| Policy Type | GRANT |
| Granted Privileges | EXECUTE |
| When Condition | has\_tag\_value('ai.model\_creator', 'anthropic') |

## Query policy definitions with Information Schema

You can query GRANT policy definitions in the current catalog using `INFORMATION_SCHEMA.ABAC_POLICY_DEFINITIONS`:

```sql
SELECT *
FROM information_schema.abac_policy_definitions
WHERE policy_type = 'GRANT';
```

For the available columns and additional examples, see [`ABAC_POLICY_DEFINITIONS`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/information-schema/abac_policy_definitions).

## System tags on foundation models in `system.ai`

Foundation models that Azure Databricks hosts in `system.ai` come pre-tagged with system tags that GRANT policies can reference directly. You do not need to tag these models yourself to use them in a policy.

| Tag | Example values |
| --- | --- |
| `ai.model_creator` | `anthropic`, `openai`, `google`, `meta` |
| `ai.model_family` | `claude-opus`, `gpt`, `gemini`, `qwen` |

For models you register in your own catalogs and schemas, apply governed tags through the standard Unity Catalog tag workflow. See [Governed tags](<../governed_tags/_index.md>).

## Policy quotas

| Resource | Limit |
| --- | --- |
| Policies per metastore (all objects) | 10,000 |
| Policies per metastore, attached directly (Beta) | 100 |
| Policies per catalog | 100 |
| Policies per schema | 100 |

GRANT and DENY policies share one combined quota for each object. These quotas are separate from the [quotas for row filter and column mask policies](<../requirements_2c7fc2/01_Compute_requirements.md#policy-quotas>).

## Audit logging

GRANT policy create, alter, and drop operations are logged under the same `createPolicy`, `deletePolicy`, `getPolicy`, and `listPolicies` actions as row filter and column mask policies. See [Audit logging](<../policies/10_Audit_logging.md#audit-logging>) for example audit log queries.
