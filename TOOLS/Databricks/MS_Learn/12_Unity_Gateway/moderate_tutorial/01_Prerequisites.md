---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/moderate_tutorial/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Add service policy guardrails to a model service - Prerequisites

[← overview](<_index.md>) · [Step 1: Apply a built-in guardrail →](<02_Step_1_Apply_a_built_in_guardrail.md>) · section 1/5 of [Tutorial: Add service policy guardrails to a model service](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Tutorial: add built-in and custom service policy guardrails to a Model Service in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A workspace enabled for Unity Catalog. See [Get started with Unity Catalog](<../../27_Unity_Catalog/get_started.md>).
- The **Unity Gateway** beta features enabled for your account, which turns on service policies and the other Unity Gateway Beta capabilities. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).
- A Model Service to govern, and `EXECUTE` on it so you can test. To create one, see [Create a custom model service](<../model_services/_index.md>) . This tutorial uses `main.default.team_chat`.
- `MANAGE` on the Model Service, to attach policies.
- `CREATE FUNCTION` on the schema where you create the custom policy functions (`main.governance` in this tutorial).
- For the built-in guardrail: the evaluator model that runs the guardrail's check (the LLM judge) is preselected, so no setup is needed. If you select a different evaluator under **Advanced options**, you need `EXECUTE` on it, plus `USE CATALOG` and `USE SCHEMA` on its catalog and schema.
