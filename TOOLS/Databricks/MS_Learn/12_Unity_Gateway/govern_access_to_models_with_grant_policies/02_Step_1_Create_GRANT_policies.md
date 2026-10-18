---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/govern_access_to_models_with_grant_policies/02_Step_1_Create_GRANT_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-access-to-models-with-grant-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern models and MCPs with GRANT policies - Step 1: Create GRANT policies

[← Requirements](<01_Requirements.md>) · [Step 3: Remove the default schema grant →](<03_Step_3_Remove_the_default_schema_g.md>) · section 2/4 of [Govern models and MCPs with GRANT policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use ABAC GRANT policies to govern access to models, model services, model provider services, and MCP services in system.ai with governed tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-access-to-models-with-grant-policies](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-access-to-models-with-grant-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Choose a model family to exclude

Models and model services in `system.ai` have system tags such as `ai.model_family` and `ai.model_creator` that are applied automatically. You can reference these tags directly in a policy without creating or assigning them yourself.

To create policy conditions based on additional tags, you can create and assign your own governed tags and reference those tags in GRANT policies.

In Catalog Explorer, inspect the models and model services you want to govern and choose an `ai.model_family` value to exclude. In the following policies, replace `<excluded-model-family>` with that value.

GRANT policies grant access only when an asset matches the policy's tag-based condition. In the following policies, a model or model service matches only when it has an `ai.model_family` tag whose value is not `<excluded-model-family>`.

### Create a governed tag for services

To govern access to model provider services and MCP services, create and assign a governed tag that identifies the services that account users can access. This tutorial uses `access_status = approved` as an example.

1. Create a governed tag named `access_status` with the allowed value `approved`. See [Manage governed tags](<../../27_Unity_Catalog/manage_governed_tags.md>).
2. Apply `access_status = approved` to each model provider service and MCP service that account users can use. For example, tag `system.ai.github` if account users should be able to invoke it. In Catalog Explorer, open the service and add the governed tag under **Tags** on its **Overview** page. You can also use the [Unity Catalog entity tag assignments API](https://docs.databricks.com/api/workspace/entitytagassignments/create). See [Add and update tags](<../../06_Data_guides/tags/04_Add_and_update_tags.md#catalog-explorer>).

### Create policies for models and services

A GRANT policy targets one securable type. Create separate policies for models and model services, using the same condition.

```sql
CREATE POLICY grant_allowed_models
ON SCHEMA system.ai
COMMENT 'Grant EXECUTE on models outside the excluded family'
TO `account users`
GRANT EXECUTE FOR MODELS
WHEN has_tag('ai.model_family')
  AND NOT has_tag_value('ai.model_family', '<excluded-model-family>');
```

```sql
CREATE POLICY grant_allowed_model_services
ON SCHEMA system.ai
COMMENT 'Grant EXECUTE on model services outside the excluded family'
TO `account users`
GRANT EXECUTE FOR MODEL SERVICES
WHEN has_tag('ai.model_family')
  AND NOT has_tag_value('ai.model_family', '<excluded-model-family>');
```

The policies automatically grant `EXECUTE` privileges on new models and model services when they have an `ai.model_family` tag that does not match the excluded value. Users do not receive `EXECUTE` privileges on assets without that tag through these policies.

Note

The preceding policies automatically grant `EXECUTE` to models and model services whose `ai.model_family` value matches the condition. If you prefer to explicitly control which models and model services account users can access, use your own governed tag instead. For example, apply `access_status = approved` to each approved model or model service, then use `has_tag_value('access_status', 'approved')` as the policy condition.

For model provider services and MCP services, the policies below grant `EXECUTE` when an administrator applies `access_status = approved`.

```sql
CREATE POLICY grant_allowed_model_provider_services
ON SCHEMA system.ai
COMMENT 'Grant EXECUTE on approved model provider services'
TO `account users`
GRANT EXECUTE FOR MODEL PROVIDER SERVICES
WHEN has_tag_value('access_status', 'approved');
```

```sql
CREATE POLICY grant_allowed_mcp_services
ON SCHEMA system.ai
COMMENT 'Grant EXECUTE on approved MCP services'
TO `account users`
GRANT EXECUTE FOR MCP SERVICES
WHEN has_tag_value('access_status', 'approved');
```

To create these policies in Catalog Explorer, open the `system.ai` schema, select **Policies** > **New policy**, and choose **Grant access**. Create one policy for each securable type. For the MCP policy, select **MCP service**, grant **EXECUTE** to **All account users**, and set a custom condition of `has_tag_value('access_status', 'approved')`. See [Create a GRANT policy](<../../27_Unity_Catalog/grant_policies/_index.md>) for the full UI steps.

## Step 2: Grant access to AI Functions

To grant access to an AI Function in `system.ai`, grant `EXECUTE` directly on the function. For example, the following statement grants access to the built-in `python_exec` function:

```sql
GRANT EXECUTE ON FUNCTION system.ai.python_exec TO `account users`;
```

Repeat this direct grant for each AI Function that users need to access. See [AI Functions Unity Catalog permissions](<../../13_Develop_agents/ai_functions_uc_permissions.md>).
