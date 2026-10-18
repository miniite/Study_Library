---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_agent_bindings_agent_framework_dura/03_Start_the_orchestration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework-durable"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a Microsoft Agent Framework agent binding in a Durable orchestration - Start the orchestration

[← Add the Durable Functions and agent call](<02_Add_the_Durable_Functions_and_agen.md>) · [Troubleshooting →](<04_Troubleshooting.md>) · section 3/4 of [Use a Microsoft Agent Framework agent binding in a Durable orchestration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Add Microsoft Agent Framework reasoning to a replay-safe Durable Functions orchestration while retaining deterministic workflow logic.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework-durable](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework-durable); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Send a valid order to the HTTP starter:

```bash
curl -X POST http://localhost:7071/orders/orchestrations \
  -H "Content-Type: application/json" \
    -d '{"order_id":"D-2048","customer":{"id":"C-1007"},"currency":"usd","shipping":{"country_or_region":"ca","method":"overnight"},"items":[{"sku":"A-100","quantity":2,"unit_price":"24.95"}]}'
```

The starter returns HTTP `202` with a Durable Functions management payload:

```json
{
  "id": "<instance-id>",
  "statusQueryGetUri": "http://localhost:7071/runtime/webhooks/durabletask/instances/<instance-id>?...",
  "sendEventPostUri": "...",
  "terminatePostUri": "...",
  "purgeHistoryDeleteUri": "..."
}
```

Copy `statusQueryGetUri` from the response and poll it until `runtimeStatus` is `Completed`:

```bash
curl "<statusQueryGetUri>"
```

The completed orchestration has an output shaped like this example:

```json
{
  "order_id": "D-2048",
  "risk_assessment": "<model-generated assessment>"
}
```

Malformed JSON returns HTTP `400` and doesn't start an orchestration. An order that is valid JSON but is missing a required field starts an orchestration and then fails in `prepare_order_activity`. Inspect the status endpoint and Functions host logs for the activity failure.
