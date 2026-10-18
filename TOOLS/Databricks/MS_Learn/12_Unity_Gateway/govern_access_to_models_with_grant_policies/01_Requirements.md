---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/govern_access_to_models_with_grant_policies/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-access-to-models-with-grant-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern models and MCPs with GRANT policies - Requirements

[← overview](<_index.md>) · [Step 1: Create GRANT policies →](<02_Step_1_Create_GRANT_policies.md>) · section 1/4 of [Govern models and MCPs with GRANT policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use ABAC GRANT policies to govern access to models, model services, model provider services, and MCP services in system.ai with governed tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-access-to-models-with-grant-policies](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-access-to-models-with-grant-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The policies in this tutorial apply to the `account users` group, which contains every account user and service principal.

You must have:

- `MANAGE` on `system.ai`, or ownership of the schema.
- Account admin or metastore admin privileges to [remove the default `EXECUTE` permission from `system.ai`](<../model_uc_permissions.md#remove-permission>).
- To create a GRANT policy with SQL, a [classic compute resource](<../../18_Compute/use_compute.md>) running Databricks Runtime 18 LTS or above. See [Compute requirements](<../../27_Unity_Catalog/grant_policies/01_Compute_requirements_What_is_a_GRA.md#compute-requirements>).
- The `CREATE` permission on governed tags, `ASSIGN` on the governed tag, and `APPLY_TAG` on the assets you tag. See [Manage permissions on governed tags](<../../27_Unity_Catalog/manage_permissions.md>).
