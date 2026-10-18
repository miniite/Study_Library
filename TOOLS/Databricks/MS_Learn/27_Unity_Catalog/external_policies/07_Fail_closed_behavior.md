---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/external_policies/07_Fail_closed_behavior"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enforce a partner guardrail with an external service policy - Fail-closed behavior

[← Review network egress before you attach a policy](<06_Review_network_egress_before_you_a.md>) · [Troubleshooting →](<08_Troubleshooting.md>) · section 7/8 of [Enforce a partner guardrail with an external service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Enforce a third-party guardrail on AI model services and MCP services with an external service policy in Unity Catalog, using a Unity Catalog HTTP connection to your guardrail vendor.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

External service policies fail closed. If your vendor's endpoint times out, returns an error, returns a response Azure Databricks can't parse, or returns a verdict other than `ALLOW` or `DENY`, Azure Databricks denies the call. You can't configure an external service policy to let traffic through when the vendor is unavailable.

In **Enforce** mode, this puts your vendor's availability and latency on the critical path of every governed call:

- Confirm your vendor's latency and availability before you enforce the policy. Azure Databricks waits about 5 seconds for a response. Slower responses are denied.
- Log mode doesn't mask endpoint problems. A failing endpoint still records `DENY` results, so many unexpected denies in Log mode are a sign to fix the endpoint before you switch to Enforce.

## Limitations

The following limitations apply:

- **Allow and deny only**: External service policies return `ALLOW` or `DENY`. They can't hold a call for human approval (`ASK`), and they can't redact or rewrite content.
- **One service at a time**: You attach a policy to a single service. Attaching one policy across many services at once isn't available.
- **UI only**: You attach external service policies through the Unity Gateway UI. Attaching them through the REST API or Terraform isn't available.
- **OAuth M2M only**: The connection must use OAuth machine-to-machine authentication.
- **Vendor support required**: Your vendor must implement the Azure Databricks external policy API. Azure Databricks doesn't provide per-vendor adapters.
