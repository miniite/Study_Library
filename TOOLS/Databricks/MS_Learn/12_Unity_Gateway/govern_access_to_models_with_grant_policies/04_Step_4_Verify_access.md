---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/govern_access_to_models_with_grant_policies/04_Step_4_Verify_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-access-to-models-with-grant-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern models and MCPs with GRANT policies - Step 4: Verify access

[← Step 3: Remove the default schema grant](<03_Step_3_Remove_the_default_schema_g.md>) · [overview ↑](<_index.md>) · section 4/4 of [Govern models and MCPs with GRANT policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Use ABAC GRANT policies to govern access to models, model services, model provider services, and MCP services in system.ai with governed tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-access-to-models-with-grant-policies](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-access-to-models-with-grant-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Confirm that the policies are attached to `system.ai`:

```sql
SHOW EFFECTIVE POLICIES ON SCHEMA system.ai;
```

Test as an account user who has no other `EXECUTE` grants to confirm the following:

- User has `EXECUTE` privileges on a model or model service with a non-excluded `ai.model_family` value.
- Users do not have `EXECUTE` privileges on a model or model service with the excluded value.
- Users do not have `EXECUTE` privileges on an asset without the `ai.model_family` tag.
- Users have `EXECUTE` privileges on a model provider service or MCP service tagged `access_status = approved`.
- Users do not have `EXECUTE` privileges on an untagged model provider service or MCP service through these policies.
- Users have `EXECUTE` privileges on an AI Function only if you granted them directly.

For the MCP check, connect an [MCP client](<../coding_agent_supported_agents.md>) as that account user and invoke a tool on a tagged service, such as `system.ai.github`. Then try an untagged MCP service in `system.ai` and confirm that the user cannot invoke it. The [coding-agent GitHub tutorial](<../govern_coding_agent_tutorial.md>) shows how to connect a client to `system.ai.github`.

To exclude a different model family, use `CREATE OR REPLACE POLICY` to update `<excluded-model-family>` in the `WHEN` conditions of both `grant_allowed_models` and `grant_allowed_model_services`. The updated policies grant `EXECUTE` only to models and model services whose `ai.model_family` value differs from the excluded value.

For model provider services and MCP services, apply or remove `access_status = approved` to change which services receive `EXECUTE`.

## Additional resources

- [ABAC GRANT policies](<../../27_Unity_Catalog/grant_policies/_index.md>)
- [Govern an MCP service](<../govern_mcp_service/_index.md>)
- [Governed tags](<../../27_Unity_Catalog/governed_tags/_index.md>)
- [Manage governed tags](<../../27_Unity_Catalog/manage_governed_tags.md>)
- [Foundation model Unity Catalog permissions](<../model_uc_permissions.md>)
- [AI Functions Unity Catalog permissions](<../../13_Develop_agents/ai_functions_uc_permissions.md>)
