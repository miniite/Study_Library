---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/detect_sensitive_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detect sensitive data with a service policy

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data)

<!-- explainer:start -->
> **From Microsoft Learn** - Detect sensitive data on AI model services and MCP services with the built-in Sensitive Data Detection service policy in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can control access to this feature from the account console **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

Sensitive Data Detection is a built-in service policy that finds sensitive data, such as personally identifiable information (PII), in requests and responses and either blocks the interaction or redacts the matched value in place. Unlike the [LLM-as-a-judge built-in policies](<../service_policies/05_Built_in_service_policies.md#built-in-service-policies>), it's deterministic and adds little latency.

You attach Sensitive Data Detection to a **Model Service**, **Model Provider Service**, or **MCP Service**. You choose which categories to look for and what happens on a match. A match can block the interaction or redact the matched value on any of these services. On an MCP service, it can additionally hold the tool call for approval.

## Sections (read in order)

1. [Attach the policy](<01_Attach_the_policy.md>)
2. [How the policy works](<02_How_the_policy_works.md>)
3. [Supported categories](<03_Supported_categories.md>)
4. [Detection accuracy](<04_Detection_accuracy.md>)
5. [Block other sensitive data with an LLM judge](<05_Block_other_sensitive_data_with_an.md>)
