---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/external_policies/01_How_external_service_policies_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enforce a partner guardrail with an external service policy - How external service policies work

[← overview](<_index.md>) · [Before you begin →](<02_Before_you_begin.md>) · section 1/8 of [Enforce a partner guardrail with an external service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Enforce a third-party guardrail on AI model services and MCP services with an external service policy in Unity Catalog, using a Unity Catalog HTTP connection to your guardrail vendor.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An external service policy has three parts:

- **A Unity Catalog HTTP connection** stores your vendor's endpoint URL and its OAuth credentials. Several policies can share one connection.
- **The external service policy** is attached to a service. It names the connection and sets the phase, rank, mode, and an optional policy configuration. Azure Databricks runs it on each request and enforces the result.
- **Your vendor's guardrail** inspects the content and returns a verdict: `ALLOW` or `DENY`, with an optional reason.

Your vendor must implement the Azure Databricks external policy API, which defines the request Azure Databricks sends and the verdict it expects back. Ask your vendor whether they support it and for the endpoint details. Azure Databricks doesn't build or maintain integrations for individual vendors.
