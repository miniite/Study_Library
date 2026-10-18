---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/conversation_simulation/06_Configuration_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/conversation-simulation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Conversation simulation - Configuration options

[← Agent function interface](<05_Agent_function_interface.md>) · [overview ↑](<_index.md>) · section 6/6 of [Conversation simulation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Generate synthetic multi-turn conversations in MLflow to test conversational agents using scenarios defined with goals and personas, then evaluate conversation quality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/conversation-simulation](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/conversation-simulation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### ConversationSimulator parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `test_cases` | `list[dict]`, `DataFrame`, or `EvaluationDataset` | Required | Test case definitions |
| `max_turns` | `int` | 10 | Maximum conversation turns before stopping |
| `user_model` | `str` | (Databricks-hosted) | Model for simulating user messages |
| `**user_llm_params` | `dict` | `{}` | Additional parameters for the user simulation LLM |

### Model selection

The simulator uses an LLM to generate realistic user messages. You can specify a different model using the `user_model` parameter:

```python
simulator = ConversationSimulator(
    test_cases=test_cases,
    user_model="anthropic:/claude-sonnet-4-20250514",
    temperature=0.7,  # Passed to the user simulation LLM
)
```

Supported model formats follow the pattern `"<provider>:/<model>"`. See the [MLflow documentation](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/custom-judges/supported-models) for the full list of supported providers.

#### Information about the models powering conversation simulation

LLM-based conversation simulation might use third-party services to simulate user interactions, including Azure OpenAI operated by Microsoft.

For Azure OpenAI, Databricks has opted out of Abuse Monitoring so no prompts or responses are stored with Azure OpenAI.

When cross-Geo processing is disabled, conversation simulation processes content in the workspace's [Databricks Geo](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos). If no eligible in-Geo model is available, the request returns a geo-restriction error. When [cross-Geo processing](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#cross-geo-processing) is enabled, conversation simulation can process content in other Geos.

Disabling Partner-powered AI features prevents conversation simulation from calling partner-powered models. You can still use conversation simulation by providing your own model.

### Conversation stopping

Conversations stop when any of these conditions are met:

- **Max turns reached**: The `max_turns` limit is hit
- **Goal achieved**: The simulator detects the user's goal has been accomplished

## Viewing results

Simulated conversations appear in the MLflow UI with special metadata:

- **Session ID**: Each conversation has a unique session ID (prefixed with `sim-`)
- **Simulation metadata**: Goal, persona, and turn number are stored on each trace

Navigate to the **Sessions** tab in your experiment to view conversations grouped by session. Select a session to see individual turns and their assessments.

## Additional resources

- [Evaluate conversations](<../evaluate_conversations/_index.md>) - Learn about static conversation evaluation and multi-turn scorers.
- [Predefined scorers](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/predefined/) - Explore predefined scorers for conversation completeness, user frustration, and more.
- [Evaluation datasets](<../build_eval_dataset/_index.md>) - Persist your test cases in evaluation datasets for reproducible testing.
