---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_service_policy/08_Debug_and_audit_a_policy_decision"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and attach a service policy - Debug and audit a policy decision

[← Verify the policy](<07_Verify_the_policy.md>) · [overview ↑](<_index.md>) · section 8/8 of [Create and attach a service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to create a service policy function and attach it to an AI service registered in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a policy blocks an interaction, the block `reason` in the `databricks_service_policy` object names the policy and gives a short explanation. See [Observe policy outcomes](#observe-policy-outcomes).

To find which policies ran on a request and what each decided, start with the [unified trace table](<../../12_Unity_Gateway/unified_trace_table/_index.md>). A metastore admin sets it up one time for all Unity Gateway services, and each request's span carries a `policy_evaluated` event for every policy and phase that ran, with the policy's name, type, and action. For a policy in **Log** mode, the event also records the would-be verdict in `policy.dry_run_action` and `policy.dry_run_reason`. See [Policy evaluation events](<../../12_Unity_Gateway/unified_trace_table_reference.md#policy-evaluation-events>).

The trace records each LLM-as-a-judge policy's action, but not the evaluator's reasoning. To see the full reasoning behind a built-in or custom **LLM-as-a-judge** decision, including the evaluator's confidence and the exact content it judged, review the evaluator model service's inference table.

An LLM-as-a-judge policy runs its prompt on a separate [evaluator model service](<../service_policies/_index.md>) (the judge). The judge's verdict isn't recorded in the protected service's inference table, which logs only the protected service's own request and response. The judge's input and verdict are captured only when an inference table is enabled on the **evaluator** model service.

### Capture the evaluator's verdicts

Enable an inference table on the model service that runs the check. You have two options:

- Enable an inference table directly on the evaluator the guardrail already uses. The default evaluator is a `system.ai` model service, and you can enable an inference table on it.
- Under **Advanced options** when you attach the policy, point the guardrail at an evaluator model service you own (it doesn't have to be a `system.ai` model), then enable an inference table on that service.

To enable an inference table, see [Log requests and responses to inference tables](<../../12_Unity_Gateway/inference_tables.md>). Turn it on before the interactions you want to audit: only evaluations that run after logging is enabled are captured, and rows can take a few minutes to appear.

### Read a verdict

Each evaluation writes one row per policy per phase to the evaluator's inference table:

- `request` is the assembled judge prompt: the policy's criteria, the JSON output contract, and the content under evaluation wrapped in `<ContentToEvaluate>` markers. For a [multi-turn](<../policy_examples/03_Multi_turn_LLM_as_a_judge_examples.md#multi-turn-llm-as-a-judge-examples>) (conversation-window) input policy, the evaluated content is the recent turns plus the latest input; otherwise it's the single message.
- `response` is the evaluator's raw completion. The verdict is the assistant message content: a JSON object with `flagged`, `confidence`, and, when `flagged` is `true`, `reason`.
- `destination_name` identifies the evaluator, and `request_id` ties the evaluation to the interaction that triggered it.

To find the evaluations where the judge flagged content, filter the evaluator's inference table on the verdict:

```sql
SELECT
  event_time,
  request_id,
  get_json_object(response, '$.choices[0].message.content') AS verdict,
  request
FROM <catalog>.<schema>.<evaluator_inference_table>
WHERE get_json_object(response, '$.choices[0].message.content') ILIKE '%"flagged":true%'
ORDER BY event_time DESC;
```

The `verdict` column shows the evaluator's decision, such as `{"flagged":true,"confidence":0.87,"reason":"..."}`. A `reason` appears only when `flagged` is `true`. A flagged verdict is the judge's decision, not proof the interaction was blocked. In **Log** mode, a would-be `DENY` is recorded here but not enforced, and the table doesn't record the mode, so confirm an actual block from the caller's `databricks_service_policy` response (see [Observe policy outcomes](#observe-policy-outcomes)). To trace one specific interaction instead, filter by its `request_id`.

Note

Audit blocks from the evaluator's inference table, not the protected service's. When an input-phase policy denies a request, Azure Databricks doesn't invoke the underlying service, so a blocked interaction may not produce a row in the protected service's inference table. Sourcing request IDs from the protected table therefore misses blocked interactions; filter the evaluator's table on the verdict instead.

### Narrow to one interaction in a large table

The evaluator's inference table has no policy-name column, and the `id` in the response body (`chatcmpl-...`) isn't the `request_id`. Narrow to the interaction you're debugging with these filters, and bound the scan by time:

- **`request_id`** (most precise): every evaluation for one interaction shares it. Capture it from the call's `databricks-request-id` response header, then filter `WHERE request_id = '<id>'`. This works for a block. Confirm that the header value matches the column, because the response body's `id` field is a different value.
- **Request content**: the judge's `request` holds the evaluated content, so a distinctive string in your prompt pins the interaction down, for example `request ILIKE '%<your marker>%'`.
- **Time**: `event_time >= current_timestamp() - INTERVAL 30 MINUTES` limits the scan.

To tell which policy produced a row, read its `request`. The system message is that policy's criteria, so you can filter and identify the policy. For example `request ILIKE '%<distinctive phrase from the policy prompt>%'`. The `reason` in the verdict usually restates the trigger.

```sql
SELECT event_time, request_id, invocation_id,
       get_json_object(response, '$.choices[0].message.content') AS verdict,
       request
FROM <catalog>.<schema>.<evaluator_inference_table>
WHERE event_time >= current_timestamp() - INTERVAL 30 MINUTES
  AND request ILIKE '%<your marker or prompt text>%'
  AND get_json_object(response, '$.choices[0].message.content') ILIKE '%"flagged":true%'
ORDER BY event_time DESC;
```

### Non-determinism and dry-run testing

The evaluator is a model, so its verdicts are non-deterministic: the same input can return different verdicts across runs, and the variation is larger across different evaluator models or when request routing spans model versions. The `reason` is short free text, not structured per-entity data, and it can quote the flagged content. For a repeatable, deterministic check, use the built-in [Sensitive Data Detection](<../detect_sensitive_data/_index.md>) policy or a custom SQL policy instead of an LLM judge.

Azure Databricks recommends attaching an LLM-as-a-judge policy in **Log** mode first, which records the verdict without blocking. Review the would-be verdicts in the [unified trace table](<../../12_Unity_Gateway/unified_trace_table/_index.md>), and enable an inference table on the evaluator if you also need its confidence and the content it judged. Inspect the verdicts on real traffic, refine the prompt and rank, then switch the policy to **Enforce**. Sensitive Data Detection runs in enforce mode only.

### Access rights

The steps above require the following privileges:

| Step | Required access |
| --- | --- |
| Attach the guardrail | `MANAGE` on the target (protected) service and `EXECUTE` on the policy function you attach. See [Step 2](#step-2-attach-the-policy-to-a-service). |
| Select a non-default evaluator | `EXECUTE` on the evaluator model service you choose, plus `USE CATALOG` and `USE SCHEMA` on its catalog and schema. See [Grant access to a model service](<../../12_Unity_Gateway/model_services/03_Grant_access_to_a_model_service.md#grant-access-to-a-model-service>). |
| Enable an inference table on the evaluator | Permission to manage the evaluator model service (for example, you created it), plus `USE CATALOG`, `USE SCHEMA`, and `CREATE TABLE` on the catalog and schema where the table is stored. See the [inference table prerequisites](<../../12_Unity_Gateway/inference_tables.md>). |
| Read the evaluator's inference table | `SELECT` on the table, plus `USE CATALOG` and `USE SCHEMA` on its catalog and schema. The model service's creator owns the table and grants access to others. |

## Limitations

The following limitations apply:

- **Transformation**: Service policies return a decision (ALLOW, DENY, or ASK) and don't transform request or response content.
- **Policy language**: Custom policy functions support only `LANGUAGE SQL`.
- **Attachment scope**: Policy attachment is UI-only and scoped to an individual service, and the policy applies to all account users. Attaching policies at the catalog or schema level, attribute-based access control (ABAC) conditions, and custom principals are not available.
