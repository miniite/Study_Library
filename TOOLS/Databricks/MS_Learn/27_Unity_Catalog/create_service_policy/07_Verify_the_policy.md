---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_service_policy/07_Verify_the_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and attach a service policy - Verify the policy

[← Attach an external service policy](<06_Attach_an_external_service_policy.md>) · [Debug and audit a policy decision →](<08_Debug_and_audit_a_policy_decision.md>) · section 7/8 of [Create and attach a service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how to create a service policy function and attach it to an AI service registered in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you attach a policy, verify that it is active and producing the expected outcomes.

Note

After you attach or change a policy, allow a short time for the change to take effect before you test. Policy changes typically take a minute or two to propagate.

### Confirm attachment

In the Unity Gateway, open the target service and view its attached policies. The policy you created appears in the list.

### Observe policy outcomes

You can confirm a policy is taking effect:

- **From the caller**: when the policy returns `DENY`, the caller receives a successful (HTTP 200) response rather than an error. The assistant turn reports that the content was blocked, and a top-level `databricks_service_policy` object carries the `reason` you specified. `ASK` pauses the call for human approval.
- **In the unified trace table**: the [unified trace table](<../../12_Unity_Gateway/unified_trace_table/_index.md>) records every request across your Unity Gateway services, with one `policy_evaluated` event for each policy and phase that ran, including the action it took. See [Policy evaluation events](<../../12_Unity_Gateway/unified_trace_table_reference.md#policy-evaluation-events>).
- **In system tables**: model and MCP activity is recorded in the [usage tables](<../../12_Unity_Gateway/usage_tracking/_index.md>), and, for a service with an inference table, full request and response payloads in its [inference table](<../../12_Unity_Gateway/inference_tables.md>).
