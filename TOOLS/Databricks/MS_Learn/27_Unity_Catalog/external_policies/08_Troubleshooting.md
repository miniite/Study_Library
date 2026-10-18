---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/external_policies/08_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enforce a partner guardrail with an external service policy - Troubleshooting

[← Fail-closed behavior](<07_Fail_closed_behavior.md>) · [overview ↑](<_index.md>) · section 8/8 of [Enforce a partner guardrail with an external service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Enforce a third-party guardrail on AI model services and MCP services with an external service policy in Unity Catalog, using a Unity Catalog HTTP connection to your guardrail vendor.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Symptom | Likely cause |
| --- | --- |
| The policy has no effect right after you attach it. | You tested within the propagation window, which typically takes 60 to 90 seconds. Wait, then try again. |
| Every call is denied. | The endpoint is unreachable, returns errors, or times out, so the policy fails closed. Check the host, path, and credentials on the connection, then check the endpoint's health with your vendor. |
| Every call is denied, and the reason says the result is unrecognized. | Your vendor returned a verdict other than `ALLOW` or `DENY`. Contact your vendor. |
| Denied calls show the default reason instead of your vendor's. | Your vendor didn't return a reason, so Azure Databricks shows the default text. |
| Log mode shows no results. | Neither the unified trace table nor an inference table on the service is set up, so Log mode results aren't recorded anywhere you can query. The policy still calls your vendor. |
| The connection saves, but calls fail. | The credentials or token endpoint are wrong. Confirm the client ID, client secret, token endpoint, and any required scopes with your vendor. |

## Next steps

- [Service policies for AI securables](<../service_policies/_index.md>)
- [Create and attach a service policy](<../create_service_policy/_index.md>)
- [Connect to external HTTP services](<../../06_Data_guides/http/_index.md>)
- [Monitor all AI activity using the unified trace table](<../../12_Unity_Gateway/unified_trace_table/_index.md>)
