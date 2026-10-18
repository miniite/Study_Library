---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/external_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enforce a partner guardrail with an external service policy

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies)

<!-- explainer:start -->
> **From Microsoft Learn** - Enforce a third-party guardrail on AI model services and MCP services with an external service policy in Unity Catalog, using a Unity Catalog HTTP connection to your guardrail vendor.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can control access to this feature from the account console **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

An external service policy enforces the decisions of a guardrail vendor you already use, such as an AI security or data-loss-prevention service, on traffic through Unity Gateway. On every governed call, Azure Databricks sends the content under evaluation to your vendor's endpoint. The vendor returns allow or deny, and Azure Databricks enforces that decision, with no changes to your applications.

You attach an external service policy to a **Model Service**, **Model Provider Service**, or **MCP Service**, the same way you attach any [service policy](<../service_policies/_index.md>).

## Sections (read in order)

1. [How external service policies work](<01_How_external_service_policies_work.md>)
2. [Before you begin](<02_Before_you_begin.md>)
3. [Step 1: Create a connection to your vendor](<03_Step_1_Create_a_connection_to_your.md>)
4. [Step 2: Attach the external service policy](<04_Step_2_Attach_the_external_service.md>)
5. [What Azure Databricks sends to your vendor](<05_What_Azure_Databricks_sends_to_you.md>)
6. [Review network egress before you attach a policy](<06_Review_network_egress_before_you_a.md>)
7. [Fail-closed behavior](<07_Fail_closed_behavior.md>)
8. [Troubleshooting](<08_Troubleshooting.md>)
