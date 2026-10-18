---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/external_policies/06_Review_network_egress_before_you_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enforce a partner guardrail with an external service policy - Review network egress before you attach a policy

[← What Azure Databricks sends to your vendor](<05_What_Azure_Databricks_sends_to_you.md>) · [Fail-closed behavior →](<07_Fail_closed_behavior.md>) · section 6/8 of [Enforce a partner guardrail with an external service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Enforce a third-party guardrail on AI model services and MCP services with an external service policy in Unity Catalog, using a Unity Catalog HTTP connection to your guardrail vendor.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An external service policy sends the content under evaluation, which can include raw model requests and responses or MCP tool arguments and results, to a third-party service. Before you attach the policy, review your vendor's data-handling practices and confirm the connection's target.

A Unity Catalog connection governs credentials and connection configuration. It doesn't restrict which network destinations are reachable. External service policies don't require a restricted network policy, so if your workspace doesn't have one, outbound access is unrestricted, and a policy can send evaluated content to any endpoint reachable through a configured connection.

Azure Databricks recommends applying a restricted-access [network policy](<../../26_Security_compliance/network_policies.md>) that allows only approved policy service destinations. See [Connections and network policies](<../../06_Data_guides/uc_connections.md#connections-and-network-policies>) and [Manage network policies for serverless egress control](<../../26_Security_compliance/manage_network_policies/_index.md>).
