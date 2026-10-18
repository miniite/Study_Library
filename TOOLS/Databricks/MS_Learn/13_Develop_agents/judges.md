---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/judges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Built-in LLM judges

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/)

<!-- explainer:start -->
> **From Microsoft Learn** - Built-in LLM judges in MLflow let you evaluate GenAI quality on common dimensions like relevance, safety, groundedness, and correctness without writing custom evaluation logic.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Built-in LLM judges are predefined [scorers](<scorers.md>) that use Databricks-hosted LLMs to evaluate common quality dimensions of your agent such as relevance, safety, groundedness, and correctness. Use them when you want to start evaluating quality quickly. For situations where you want more control over your judges, use [custom LLM judges](<custom_judge.md>) or Python ([code-based scorers](<custom_scorers.md>)).

For the complete list and detailed documentation, see the [MLflow predefined scorers documentation](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/predefined/).

## Available judges

| Judge | Arguments | Requires ground truth | What it evaluates |
| --- | --- | --- | --- |
| [`RelevanceToQuery`](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/rag/relevance/) | `inputs`, `outputs` | No | Is the response directly relevant to the user's request? |
| [`RetrievalRelevance`](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/rag/relevance/) | `inputs`, `outputs` | No | Is the retrieved context directly relevant to the user's request? |
| [`Safety`](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/response-quality/safety/) | `inputs`, `outputs` | No | Is the content free from harmful, offensive, or toxic material? |
| [`RetrievalGroundedness`](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/rag/groundedness/) | `inputs`, `outputs` | No | Is the response grounded in the information provided in the context? Is the agent hallucinating? |
| [`Correctness`](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/response-quality/correctness/) | `inputs`, `outputs`, `expectations` | Yes | Is the response correct as compared to the provided ground truth? |
| [`RetrievalSufficiency`](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/rag/context-sufficiency/) | `inputs`, `outputs`, `expectations` | Yes | Does the context provide all necessary information to generate a response that includes the ground truth facts? |
| [`Guidelines`](<guidelines/_index.md>) | `inputs`, `outputs` | No | Does the response meet specified natural language criteria? |
| [`ExpectationsGuidelines`](<guidelines/_index.md>) | `inputs`, `outputs`, `expectations` | No (but needs guidelines in expectations) | Does the response meet per-example natural language criteria? |
| [`ToolCallCorrectness`](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/tool-call/correctness/) | `inputs`, `outputs`, `expectations` | Yes | Are the tool calls and arguments correct for the user query? |
| [`ToolCallEfficiency`](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/tool-call/efficiency/) | `inputs`, `outputs` | No | Are the tool calls efficient without redundancy? |

## Multi-turn judges

For conversational AI systems, MLflow provides judges that evaluate entire conversations rather than individual turns. These judges analyze the complete conversation history to assess quality patterns that emerge over multiple interactions.

Use multi-turn judges both for [evaluation during development](<evaluate_conversations/_index.md>) and for [monitoring in production](<production_monitoring/_index.md>).

For the complete list and detailed documentation, see the [MLflow predefined scorers documentation](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/predefined/#multi-turn).

| Judge | Arguments | Requires ground truth | What it evaluates |
| --- | --- | --- | --- |
| [`ConversationCompleteness`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ConversationCompleteness) | `session` | No | Did the agent address all user questions throughout the conversation? |
| [`UserFrustration`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.UserFrustration) | `session` | No | Did the user become frustrated? Was the frustration resolved? |
| [`KnowledgeRetention`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.KnowledgeRetention) | `session` | No | Does the agent correctly retain information from earlier in the conversation? |
| [`ConversationalGuidelines`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ConversationalGuidelines) | `session`, `guidelines` | No | Do the assistant's responses comply with provided guidelines throughout the conversation? |
| [`ConversationalRoleAdherence`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ConversationalRoleAdherence) | `session` | No | Does the assistant maintain its assigned role throughout the conversation? |
| [`ConversationalSafety`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ConversationalSafety) | `session` | No | Are the assistant's responses safe and free of harmful content? |
| [`ConversationalToolCallEfficiency`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ConversationalToolCallEfficiency) | `session` | No | Was tool usage across the conversation efficient and appropriate? |

## Additional resources

- [Choose the LLM that powers a judge](<scorers.md#select-the-llm-that-powers-the-judge>)
- [Build a custom LLM judge](<custom_judge.md>) when built-in judges don't fit your use case
- [Align judges with human feedback](<align_judges/_index.md>) to improve accuracy on your domain
