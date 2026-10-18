---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/external_policies/04_Step_2_Attach_the_external_service"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enforce a partner guardrail with an external service policy - Step 2: Attach the external service policy

[← Step 1: Create a connection to your vendor](<03_Step_1_Create_a_connection_to_your.md>) · [What Azure Databricks sends to your vendor →](<05_What_Azure_Databricks_sends_to_you.md>) · section 4/8 of [Enforce a partner guardrail with an external service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Enforce a third-party guardrail on AI model services and MCP services with an external service policy in Unity Catalog, using a Unity Catalog HTTP connection to your guardrail vendor.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In the workspace sidebar, click **AI Gateway**.
2. Select the service to govern: a model service on the **Models** tab, a model provider service on the **Providers** tab, or an MCP service on the **MCPs** tab.
3. Open the **Policies** tab, then click **New policy**.
4. Enter a **Name** for the policy.
5. In **Guardrail type**, select **External**.
6. Set the **Rank** to control evaluation order relative to other policies on the service. The lowest rank runs first on the request and last on the response, and a `DENY` stops all later ranks. At the same rank, only a `DENY` from a blocking LLM-as-a-judge policy skips the call to your vendor. A `DENY` from a custom SQL policy or another sequential policy at the same rank doesn't, so your vendor still receives the content. To skip the vendor call when that policy denies, put it at a rank that's evaluated before the external service policy's rank. See [Order of evaluation](<../service_policies/04_Order_of_evaluation.md#order-of-evaluation>).
7. Under **Phase**, select **Input guardrails** (before the service is called), **Output guardrails** (after it responds), or both. Choose input only if your vendor inspects only requests. Each phase is a separate call to your vendor, so selecting both phases roughly doubles the number of calls.
8. Select the connection. Choose **Use existing connection** and select it from the list, or choose **Create new connection** and complete the fields from [Step 1](#step-1-create-a-connection-to-your-vendor).
9. (Optional) In **Policy configuration**, enter a JSON object, for example `{"profile": "strict"}`. Azure Databricks doesn't read this value. It passes the text to your vendor on every request, exactly as you entered it. Your vendor's documentation lists the keys it accepts. Leave it empty if your vendor doesn't need one.
10. Expand **Advanced options** and select a **Mode**:
    - **Enforce** applies the vendor's decision. A `DENY` blocks the call.
    - **Log** evaluates the policy and records the would-be verdict without blocking anything. Review the results in the [unified trace table](<../../12_Unity_Gateway/unified_trace_table/_index.md>), where each evaluation is a `policy_evaluated` event with the would-be verdict in `policy.dry_run_action` and `policy.dry_run_reason`. See [Policy evaluation events](<../../12_Unity_Gateway/unified_trace_table_reference.md#policy-evaluation-events>). If the service has an [inference table](<../../12_Unity_Gateway/inference_tables.md>), results are also recorded there.
11. Click **Create policy**.

Azure Databricks recommends starting in **Log** mode. Let real traffic flow through the policy, review what it would have blocked, and then switch to **Enforce**.

Note

Log mode doesn't block calls, but every evaluation still calls your vendor and uses whatever quota or per-call charges your vendor contract includes. Set up the unified trace table, or an inference table on the service, before you start, so you can review the evaluations you pay for.

## Step 3: Test the policy

After you attach or change a policy, allow time for the change to propagate before you test. Propagation typically takes 60 to 90 seconds.

Then send a request that your vendor's guardrail should catch. In **Enforce** mode, Azure Databricks blocks the call and returns a successful (HTTP 200) response with a `databricks_service_policy` object, as for any blocking service policy. See [Policy decisions](<../service_policies/02_Policy_decisions.md#policy-decisions>). The block `reason` is your vendor's explanation. If your vendor doesn't return one, the caller sees the default reason:

> Access denied: this request is not permitted by a policy on this service.
