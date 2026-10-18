---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/manual_tracing/04_Node_js_TypeScript"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manual and custom tracing - Node.js / TypeScript

[← The `mlflow.start_span()` context manager](<03_The_mlflow_start_span_context_mana.md>) · [Combine automatic and manual tracing →](<05_Combine_automatic_and_manual_traci.md>) · section 4/9 of [Manual and custom tracing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Instrument agents manually with @mlflow\.trace, mlflow\.start\_span, or the TypeScript SDK for precise control when automatic tracing needs supplementing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [`mlflow-tracing`](https://www.npmjs.com/package/mlflow-tracing) npm package brings MLflow tracing to TypeScript and JavaScript agents. The API mirrors the Python approach: a function-wrapping API (equivalent to the decorator), a block-tracing API (equivalent to `start_span`), and a class method decorator for TypeScript 5.0+.

### Set up

```typescript
import * as mlflow from 'mlflow-tracing';

mlflow.init({
  trackingUri: 'databricks',
  experimentId: '<your-experiment-id>',
});
```

Find the experiment ID in your Databricks workspace under **AI/ML > Experiments > GenAI apps & agents** by clicking the ![Info icon.](<../../_media/infoicon_a0d245_573e35.svg>) icon. Configure credentials with environment variables:

```bash
export DATABRICKS_TOKEN=<personal-access-token>
export DATABRICKS_HOST=https://<workspace>.cloud.databricks.com
```

### Trace a function

Wrap any function with `mlflow.trace()` to create a traced version. MLflow captures inputs, outputs, exceptions, and latency automatically. Nested traced calls produce a multi-span trace reflecting the call hierarchy.

```typescript
const getWeather = async (city: string) => `The weather in ${city} is sunny`;
const tracedGetWeather = mlflow.trace(getWeather, { name: 'get-weather' });
const result = await tracedGetWeather('San Francisco');
```

### Class method decorator (TypeScript 5.0+)

```typescript
class MyAgent {
  @mlflow.trace({ spanType: mlflow.SpanType.LLM })
  generateText(prompt: string) {
    return "It's sunny in Seattle!";
  }
}
```

### Trace a code block

Use `mlflow.withSpan()` to trace a block of code — the TypeScript equivalent of `mlflow.start_span()`:

```typescript
const result = await mlflow.withSpan(async (span: mlflow.Span) => "It's sunny in Seattle!", {
  name: 'generateText',
  spanType: mlflow.SpanType.TOOL,
  inputs: { prompt: question },
});
```

### Automatic tracing for OpenAI

Wrap the OpenAI client with `tracedOpenAI` to trace all calls automatically:

```typescript
import { OpenAI } from 'openai';
import { tracedOpenAI } from 'mlflow-openai';

const client = tracedOpenAI(new OpenAI());
const response = await client.chat.completions.create({
  model: 'gpt-4o-mini',
  messages: [{ role: 'user', content: "What's the weather in Seattle?" }],
});
```

For a complete working example, see the [TypeScript full-stack example](https://github.com/mlflow/mlflow/tree/main/examples/mlflow-tracing/typescript-openai) on GitHub.
