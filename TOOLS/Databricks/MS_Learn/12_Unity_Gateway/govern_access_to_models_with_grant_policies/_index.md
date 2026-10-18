---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/govern_access_to_models_with_grant_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-access-to-models-with-grant-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern models and MCPs with GRANT policies

**Learn page, split into 4 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-access-to-models-with-grant-policies)

<!-- explainer:start -->
> **From Microsoft Learn** - Use ABAC GRANT policies to govern access to models, model services, model provider services, and MCP services in system.ai with governed tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-access-to-models-with-grant-policies](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-access-to-models-with-grant-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use ABAC [GRANT policies](<../../27_Unity_Catalog/grant_policies/_index.md>) to govern access to models, model services, model provider services, and MCP services in the `system.ai` schema. Instead of maintaining a direct grant on every object, create one policy for each supported securable type and match assets by their governed tags.

The examples use [Databricks-provided MCP Services](<../built_in_mcp_services/_index.md>) in `system.ai`, such as `system.ai.github`. The same tag and GRANT policy steps apply to an [MCP Service you register](<../register_mcp_service.md>) in another schema. Replace `system.ai` with that schema and review its existing grants before changing them.

By the end of this tutorial, you can:

- Dynamically grant access to models, model services, model provider services, and MCP services using governed tags.
- Remove access to a selected model family while keeping other tagged models and model services available, along with approved model provider services and MCP services.

The walkthrough uses the `ai.model_family` system tag that Azure Databricks applies to models and model services in `system.ai`. For model provider services and MCP services, it uses a user-defined governed tag, `access_status = approved`.

Important

GRANT policies do not support Unity Catalog functions. Removing the default `EXECUTE` privilege from `system.ai` also removes access to AI Functions. This tutorial shows how to grant access to required functions with direct grants.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 1: Create GRANT policies](<02_Step_1_Create_GRANT_policies.md>)
3. [Step 3: Remove the default schema grant](<03_Step_3_Remove_the_default_schema_g.md>)
4. [Step 4: Verify access](<04_Step_4_Verify_access.md>)
