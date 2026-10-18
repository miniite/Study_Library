---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/grant_policies/01_Compute_requirements_What_is_a_GRA"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC GRANT policies - Compute requirements + What is a GRANT policy

[← overview](<_index.md>) · [Supported securable types and privileges →](<02_Supported_securable_types_and_priv.md>) · section 1/9 of [ABAC GRANT policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Azure Databricks Unity Catalog ABAC GRANT policies dynamically grant privileges on supported securable types based on governed tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Compute requirements

Using SQL to create, modify, or drop GRANT policies requires a [classic compute resource](<../../18_Compute/use_compute.md>) running Databricks Runtime 18 LTS or above.

Note

Databricks Runtime 18 is newer than Databricks Runtime 18.0, 18.1, and 18.2. Features that would previously have shipped as a later numbered version now ship as dated updates to Databricks Runtime 18 instead. For details, see [About unified release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/18#unified-format).

A GRANT policy is an attribute-based access control policy that dynamically grants Unity Catalog privileges to [securable objects](<../permissions_concepts/01_Securable_objects.md#securable-objects>) whose governed tags match the policy's condition. Unity Catalog evaluates the policy's `WHEN` condition against the governed tags on each securable object in the policy's scope every time access is checked, and grants the privilege on every securable object that matches.

In comparison, direct `GRANT` statements assign privileges on securable objects identified by their three-level namespace (`catalog.schema.object`).

GRANT policies can reference either [governed tags you create yourself](<../governed_tags/_index.md>) or [system tags](<../../06_Data_guides/tags/02_Governed_tags.md#system-tags>) predefined by Azure Databricks in their conditions.

### GRANT policy examples

These examples apply to both customer-registered MLflow models and Azure Databricks-hosted foundation models in `system.ai`. For information on how MLflow models are registered in Unity Catalog, see [Manage model lifecycle in Unity Catalog](<../../15_Machine_learning/manage_model_lifecycle/_index.md>). For Azure Databricks-hosted foundation models, see [Discover models in Unity Catalog](<../../12_Unity_Gateway/pretrained_models.md>).

The following policy uses the `lifecycle` governed tag applied to customer-registered MLflow models in `production.ml_models`. The policy grants `EXECUTE` only on models tagged `lifecycle = 'production'`:

```sql
CREATE POLICY grant_production_model_access
ON SCHEMA production.ml_models
COMMENT 'Grant EXECUTE on production MLflow models'
TO `analysts`
GRANT EXECUTE FOR MODELS
WHEN has_tag_value('lifecycle', 'production');
```

The following policy uses the pre-applied `ai.model_creator` system tag to grant `EXECUTE` on every Anthropic-hosted foundation model in `system.ai` to `data_scientists`, except `contractors`. The policy automatically covers any Anthropic model Azure Databricks adds later:

```sql
CREATE POLICY grant_anthropic_foundation_models
ON SCHEMA system.ai
COMMENT 'Grant EXECUTE on Anthropic foundation models'
TO `data_scientists`
EXCEPT `contractors`
GRANT EXECUTE FOR MODELS
WHEN has_tag_value('ai.model_creator', 'anthropic');
```

The equivalent access using direct grants requires one statement per model in `system.ai`, reissued as Azure Databricks adds new Anthropic models:

```sql
GRANT EXECUTE ON MODEL `system`.`ai`.`databricks-claude-sonnet-4-6` TO `data_scientists`;
GRANT EXECUTE ON MODEL `system`.`ai`.`databricks-claude-opus-4-7` TO `data_scientists`;
GRANT EXECUTE ON MODEL `system`.`ai`.`databricks-claude-haiku-4-5` TO `data_scientists`;
```

GRANT policies differ from row filter and column mask policies in two ways:

- Row filter and column mask policies restrict the content of data a user can already access. GRANT policies determine whether the user can access the object at all.
- Row filter and column mask policies require a user-defined function (UDF) to implement the filter or mask. GRANT policies do not use UDFs. The condition is expressed inline in the policy definition.

The privileges you can grant depend on the securable type. For the full list of supported types and their policy-grantable privileges, see [Supported securable types and privileges](#supported-types).
