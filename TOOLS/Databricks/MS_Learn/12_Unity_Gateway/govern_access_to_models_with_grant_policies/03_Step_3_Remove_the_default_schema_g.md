---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/govern_access_to_models_with_grant_policies/03_Step_3_Remove_the_default_schema_g"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-access-to-models-with-grant-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern models and MCPs with GRANT policies - Step 3: Remove the default schema grant

[← Step 1: Create GRANT policies](<02_Step_1_Create_GRANT_policies.md>) · [Step 4: Verify access →](<04_Step_4_Verify_access.md>) · section 3/4 of [Govern models and MCPs with GRANT policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use ABAC GRANT policies to govern access to models, model services, model provider services, and MCP services in system.ai with governed tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-access-to-models-with-grant-policies](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-access-to-models-with-grant-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you create the GRANT policies, remove the default schema-level `EXECUTE` grant.

Review direct `EXECUTE` grants on MCP services and their parent schema before relying on the tag condition to restrict access. A direct or inherited grant can still allow access to an untagged service. See [How GRANT policies interact with direct grants](<../../27_Unity_Catalog/grant_policies/_index.md>).

Before you revoke `EXECUTE`, ensure that `account users` can still use the catalog and schema:

```sql
GRANT USE CATALOG ON CATALOG system TO `account users`;
GRANT USE SCHEMA ON SCHEMA system.ai TO `account users`;
```

Revoke the default grant:

```sql
REVOKE EXECUTE ON SCHEMA system.ai FROM `account users`;
```

Warning

This change affects every account user and every executable asset in `system.ai`, including models, model services, model provider services, MCP services, and AI Functions.
