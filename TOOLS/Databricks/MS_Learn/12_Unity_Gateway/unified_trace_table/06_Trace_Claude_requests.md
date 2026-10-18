---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/unified_trace_table/06_Trace_Claude_requests"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor all AI activity using the unified trace table - Trace Claude requests

[← Send client-side traces from your application](<05_Send_client_side_traces_from_your.md>) · [Permissions and access control →](<07_Permissions_and_access_control.md>) · section 6/8 of [Monitor all AI activity using the unified trace table](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Monitor all AI activity across model services, MCP services, and agents using the unified trace table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Gateway integrates with Claude's OpenTelemetry support to record Claude Messages API requests and Claude Managed Agents sessions as spans in the unified trace table. There are two sources of Claude spans: the Claude SDK emits client-side spans from your application, and the Claude Console exports server-side spans for Messages API requests and Managed Agents sessions. You can use either source, or both.

You can trace the following:

- **Messages API requests**: Each request with its model, latency, and token usage. If you enable content capture, spans also include prompts and responses.
- **Claude Managed Agents sessions**: Each agent turn with its model requests, tool use, and token usage, so you can follow what an agent did step by step.

For details about what each source records, see [Anthropic's OpenTelemetry documentation](https://platform.claude.com/docs/en/manage-claude/opentelemetry).

### Claude SDK

The SDK emits client-side spans for the API requests that your application makes. The SDK uses your application's registered tracer provider, so after you set up the tracer provider in [Send spans with an OpenTelemetry SDK](#send-spans-with-opentelemetry), no SDK-specific exporter is required. The Azure Databricks token in that setup authenticates only the span exporter. Your Anthropic requests go directly to Anthropic and use your Anthropic API key.

#### Python

1. Install or upgrade to the latest `anthropic` package, for example `pip install --upgrade anthropic`.
2. Install the OpenTelemetry packages and register the tracer provider as described in [Send spans with an OpenTelemetry SDK](#send-spans-with-opentelemetry).
3. Create a Claude SDK client and send a request:

   ```python
   import anthropic

   # Uses your Anthropic API key from the ANTHROPIC_API_KEY environment variable.
   client = anthropic.Anthropic()

   message = client.messages.create(
       model="claude-opus-5-5",
       max_tokens=256,
       messages=[
           {"role": "user", "content": "What is a mixture of experts model?"},
       ],
   )
   ```

#### TypeScript

1. Install or upgrade to the latest `@anthropic-ai/sdk` package, for example `npm install @anthropic-ai/sdk@latest`.
2. Install the OpenTelemetry packages and register the tracer provider as described in [Send spans with an OpenTelemetry SDK](#send-spans-with-opentelemetry).
3. Create a Claude SDK client and send a request:

   ```typescript
   import Anthropic from '@anthropic-ai/sdk';

   // Uses your Anthropic API key from the ANTHROPIC_API_KEY environment variable.
   const client = new Anthropic();

   const message = await client.messages.create({
     model: 'claude-opus-5-5',
     max_tokens: 256,
     messages: [{ role: 'user', content: 'What is a mixture of experts model?' }],
   });
   ```

#### What the Claude SDK records

Spans follow the OpenTelemetry GenAI semantic conventions: one span per API request (for example, `anthropic.messages.create`), with token usage recorded in `gen_ai.usage.*` attributes. For streaming responses, the request span ends when the stream is fully read or closed.

The SDK supports the following additional options. The examples use the Python SDK:

- **Content mode**: By default, spans carry metadata only (`metadata_only`). To include prompts and responses in spans, set `traces.content_mode` to `content` (for example, `Anthropic(open_telemetry={"tracer_provider": provider, "traces": {"content_mode": "content"}})`). The `tracer_provider` key is only needed to send this client's spans to a different provider than the globally registered one. Prompt and response content lands in the trace table, so scope access to it with ABAC policies or PII redaction as described in [Permissions and access control](#permissions). Content that exceeds the SDK's per-span content limit is truncated, with older input messages truncated first. Images and documents contribute their type only, not their data.
- **Conversation ID**: To group requests into a conversation, pass a per-request conversation ID: `client.with_options(open_telemetry={**client.open_telemetry, "conversation_id": "<conversation-id>"})`. `with_options` replaces the whole `open_telemetry` setting, so merge in the client's existing settings to keep options such as the content mode.
- **Disable tracing**: Pass `open_telemetry=False` to disable tracing for one client. The `ANTHROPIC_OPEN_TELEMETRY` environment variable controls tracing for all clients, and `ANTHROPIC_OPEN_TELEMETRY_TRACES_CONTENT_MODE` sets the content mode, for example `ANTHROPIC_OPEN_TELEMETRY_TRACES_CONTENT_MODE=content`.

### Claude Console

To send the Console's server-side spans to the unified trace table, add a Azure Databricks telemetry destination. Client-side spans from your application, such as SDK calls and the tools your app runs, come from [Claude SDK](#claude-sdk) tracing.

1. In the Claude Console, go to [Telemetry destinations](https://platform.claude.com/settings/telemetry-destinations).
2. Add a Azure Databricks destination, then enter your workspace URL and a Azure Databricks personal access token.

The [Requirements](#client-side-trace-requirements) above, including token-principal attribution, also apply to Console spans.

### Count tokens

If you send spans from both the Claude SDK and the [Claude Console](#claude-console) to the same trace table, each request produces two `anthropic.messages.create` spans with the same token counts: a `SPAN_KIND_CLIENT` span from the SDK and a `SPAN_KIND_SERVER` span from the API. To count each request a single time, sum `gen_ai.usage.*` attributes over one span kind only. The following query uses the SDK's client spans. If you send spans only from the Claude Console, use `kind = 'SPAN_KIND_SERVER'` instead.

```sql
SELECT
  sum(attributes:`gen_ai.usage.input_tokens`::bigint) AS input_tokens,
  sum(attributes:`gen_ai.usage.output_tokens`::bigint) AS output_tokens
FROM <catalog>.<schema>.<table_name>
WHERE name = 'anthropic.messages.create'
  AND kind = 'SPAN_KIND_CLIENT';
```
