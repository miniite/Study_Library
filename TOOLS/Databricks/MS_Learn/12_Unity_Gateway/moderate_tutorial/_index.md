---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/moderate_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Add service policy guardrails to a model service

**Learn page, split into 5 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Tutorial: add built-in and custom service policy guardrails to a Model Service in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Service policies are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Unity Gateway is generally available, but its beta capabilities are enabled separately. An account admin must turn on the **Unity Gateway** beta features from the account console **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

This tutorial walks through adding guardrails to a [Model Service](<../model_services/_index.md>), in two complementary ways. On Azure Databricks, guardrails are [service policies](<../../27_Unity_Catalog/service_policies/_index.md>). A model service can front a Azure Databricks-hosted model or an **external** provider such as OpenAI, Anthropic, or Google, and you govern both the same way:

- **Built-in service policies (guardrails)**: managed, Azure Databricks-provided checks for common risks such as PII, unsafe content, jailbreak attempts, and hallucinations. You attach one by selecting it in the UI, with no code to write.
- **Custom service policies**: SQL functions you write for rules specific to your organization, such as a confidential project codename or a banned response pattern.

For service policy concepts, the built-in guardrails, and the full authoring reference, see [Service policies for AI securables](<../../27_Unity_Catalog/service_policies/_index.md>), [Create and attach a service policy](<../../27_Unity_Catalog/create_service_policy/_index.md>), and [Service policy function reference](<../../27_Unity_Catalog/policy_function_reference.md>).

You attach both the same way, from a model service's **Policies** tab in the Unity Gateway UI, and you can mix them. Azure Databricks evaluates each at two points:

- The input phase (ON CALL) before it invokes the model.
- The output phase (ON RESULT) after the model responds.

In the UI, you select the phase when you attach the policy. A custom policy can also scope itself to one phase by branching on `event:type`.

**Scenario:** Your team exposes an LLM through a Model Service (`main.default.team_chat`) that apps and agents call. You want to block unsafe or harmful content with a managed guardrail, block any prompt that mentions a confidential project, and block responses that contain an insecure link, all without changing application code.

By the end of this tutorial, you have:

- A built-in unsafe-content guardrail on the service.
- A custom request policy that blocks a confidential codename on the input phase (ON CALL).
- A custom response policy that blocks insecure links on the output phase (ON RESULT).
- All three attached and verified from the model service's playground.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Step 1: Apply a built-in guardrail](<02_Step_1_Apply_a_built_in_guardrail.md>)
3. [Step 2: Add a custom request policy](<03_Step_2_Add_a_custom_request_policy.md>)
4. [Step 3: Add a custom response policy](<04_Step_3_Add_a_custom_response_polic.md>)
5. [Step 4: Verify](<05_Step_4_Verify.md>)
