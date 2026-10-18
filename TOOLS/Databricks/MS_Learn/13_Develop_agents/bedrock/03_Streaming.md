---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/bedrock/03_Streaming"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/bedrock"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing Amazon Bedrock with MLflow - Streaming

[← Basic Example](<02_Basic_Example.md>) · [Function Calling Agent →](<04_Function_Calling_Agent.md>) · section 3/4 of [Tracing Amazon Bedrock with MLflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Tracing Amazon Bedrock
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/bedrock](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/bedrock); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow supports tracing streaming calls to Amazon Bedrock APIs. The generated trace shows the aggregated output message in the `Chat` tab, while the individual chunks are displayed in the `Events` tab.

```python
response = bedrock.converse_stream(
    modelId="anthropic.claude-3-5-sonnet-20241022-v2:0",
    messages=[
        {
            "role": "user",
            "content": [
                {"text": "Describe the purpose of a 'hello world' program in one line."}
            ],
        }
    ],
    inferenceConfig={
        "maxTokens": 300,
        "temperature": 0.1,
        "topP": 0.9,
    },
)

for chunk in response["stream"]:
    print(chunk)
```

![Bedrock Stream Tracing](<../../_media/bedrock_tracing_stream_59405c_5d60a5.png>)

Warning

MLflow does not create a span immediately when the streaming response is returned. Instead, it creates a span when the streaming chunks are **consumed**, for example, the for-loop in the code snippet above.
