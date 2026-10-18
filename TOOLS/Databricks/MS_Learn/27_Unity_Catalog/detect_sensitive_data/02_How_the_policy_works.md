---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/detect_sensitive_data/02_How_the_policy_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detect sensitive data with a service policy - How the policy works

[← Attach the policy](<01_Attach_the_policy.md>) · [Supported categories →](<03_Supported_categories.md>) · section 2/5 of [Detect sensitive data with a service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Detect sensitive data on AI model services and MCP services with the built-in Sensitive Data Detection service policy in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you attach the policy, you set three things:

- Categories (required): the types of sensitive data to detect. See [Supported categories](#supported-categories).
- Action: what happens on a match. The available actions depend on the service type.
  - Block (all services): Azure Databricks denies the interaction. On a model or model provider service, instead of an error the caller receives a successful (HTTP 200) response whose assistant turn names the service policy that blocked, and a top-level `databricks_service_policy` object carries the block `reason`, which names the matched categories, for example `Detected sensitive data (US_SSN, CREDIT_CARD).` On an MCP service, the tool call is denied.
  - Redact (all services): Azure Databricks replaces each matched value with a placeholder token, such as `[US_SSN]`, and forwards the rewritten content. On a model or model provider service, the model receives the redacted request and the caller receives the redacted response. On an MCP service, Azure Databricks redacts the matched values in the tool-call arguments on the input phase and in the tool result on the output phase. The built-in policy transforms content rather than only returning a decision.
  - Ask (MCP services only): Azure Databricks holds the tool call for human approval before it runs, using the same [elicitation flow](<../create_service_policy/_index.md>) as a custom `ASK` policy. Ask applies to the input phase; on the output phase, a match blocks instead, because the tool has already run.
- Phase: whether the policy runs on the input, the output, or both. On an MCP service, the input phase inspects the tool-call arguments and the output phase inspects the tool result.

Because detection is deterministic, Azure Databricks tunes blocking and redaction separately. Redaction fires on the category's format, plus a checksum where one applies, which favors catching more. Blocking is stricter for categories that are just a run of digits, since it requires a checksum or a nearby context word, so a random number doesn't deny a request. Distinctive formats such as email and IP addresses block on the match alone.
