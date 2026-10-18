---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/external_policies/05_What_Azure_Databricks_sends_to_you"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enforce a partner guardrail with an external service policy - What Azure Databricks sends to your vendor

[← Step 2: Attach the external service policy](<04_Step_2_Attach_the_external_service.md>) · [Review network egress before you attach a policy →](<06_Review_network_egress_before_you_a.md>) · section 5/8 of [Enforce a partner guardrail with an external service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Enforce a third-party guardrail on AI model services and MCP services with an external service policy in Unity Catalog, using a Unity Catalog HTTP connection to your guardrail vendor.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On each evaluation, Azure Databricks sends your vendor the content under evaluation, the name of the governed service, and the policy configuration you set. The content depends on the service and the phase:

| Service | Phase | Content sent |
| --- | --- | --- |
| MCP Service | Input | The tool name and its arguments. |
| MCP Service | Output | The tool result, along with the originating tool call. |
| Model Service or Model Provider Service | Input | The full model request body, such as the messages. |
| Model Service or Model Provider Service | Output | The full model response body, along with the originating request. |

Model request and response bodies are sent in the API format the caller used, such as OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, or Gemini. Azure Databricks doesn't convert them to a common format.

Azure Databricks sends your vendor content only, not the caller's identity. When the request has a trace, Azure Databricks also sends its trace ID, so you can match an evaluation in your vendor's logs to the request.
