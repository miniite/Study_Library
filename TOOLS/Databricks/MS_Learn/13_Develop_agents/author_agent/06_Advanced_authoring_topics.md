---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/author_agent/06_Advanced_authoring_topics"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run agents on Databricks Apps using the legacy agent server - Advanced authoring topics

[← Step 4. Govern LLM usage from your agents on Databricks Apps with Unity Gateway](<05_Step_4_Govern_LLM_usage_from_your.md>) · [Step 5. Run the agent app locally →](<07_Step_5_Run_the_agent_app_locally.md>) · section 6/9 of [Run agents on Databricks Apps using the legacy agent server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Deploy an agent to Databricks Apps with the legacy MLflow AgentServer, and see how it compares to the Agent Bricks CLI, DurableAgentServer, and Agent Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Streaming responses

### Streaming responses

Streaming allows agents to send responses in real-time chunks instead of waiting for the complete response. To implement streaming with [`ResponsesAgent`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ResponsesAgent), emit a series of delta events followed by a final completion event:

1. **Emit delta events**: Send multiple [`output_text.delta`](https://platform.openai.com/docs/api-reference/responses_streaming/response/output_text/delta) events with the same `item_id` to stream text chunks in real-time.
2. **Finish with done event**: Send a final [`response.output_item.done`](https://platform.openai.com/docs/api-reference/responses_streaming/response/output_item/done) event with the same `item_id` as the delta events containing the complete final output text.

Each delta event streams a chunk of text to the client. The final done event contains the complete response text and signals Databricks to do the following:

- Trace your agent's output with MLflow tracing
- Aggregate streamed responses in Unity Gateway inference tables
- Show the complete output in the AI Playground UI

**Streaming error propagation**

Azure Databricks propagates any errors encountered while streaming with the last token under `databricks_output.error`. It is up to the calling client to properly handle and surface this error.

```bash
{
  "delta": …,
  "databricks_output": {
    "trace": {...},
    "error": {
      "error_code": BAD_REQUEST,
      "message": "TimeoutException: Tool XYZ failed to execute."
    }
  }
}
```

Custom inputs and outputs

### Custom inputs and outputs

Some scenarios might require additional agent inputs, such as `client_type` and `session_id`, or outputs like retrieval source links that should not be included in the chat history for future interactions.

For these scenarios, MLflow [`ResponsesAgent`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ResponsesAgent) natively supports the fields `custom_inputs` and `custom_outputs`. You can access the custom inputs via `request.custom_inputs` in the framework examples above.

The [Agent Evaluation review app](<../human_feedback.md>) does not support rendering traces for agents with additional input fields.

**Provide `custom_inputs` in the AI Playground and review app**

If your agent accepts additional inputs using the `custom_inputs` field, you can manually provide these inputs in both the [AI Playground](<../../04_Get_started_tutorials/gen_ai_llm_agent.md>) and the [review app](<../human_feedback.md>).

1. In either the AI Playground or the Agent Review App, select the gear icon ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>).
2. Enable **custom\_inputs**.
3. Provide a JSON object that matches your agent's defined input schema.

   ![Provide custom_inputs in the AI playground.](<../../_media/playground_custom_input_821654_4b7bc1.png>)
