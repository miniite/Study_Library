---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/deep_eval/02_Available_DeepEval_scorers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/deep-eval"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# DeepEval scorers - Available DeepEval scorers

[← Requirements + Quick start](<01_Requirements_Quick_start.md>) · [Configuration →](<03_Configuration.md>) · section 2/3 of [DeepEval scorers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Use DeepEval scorers with MLflow to evaluate RAG systems, agents, conversational AI, and safety in your agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/deep-eval](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/deep-eval); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### RAG metrics

These scorers evaluate retrieval quality and answer generation in retrieval-augmented generation (RAG) applications.

| Scorer | What does it evaluate? | DeepEval Docs |
| --- | --- | --- |
| [`AnswerRelevancy`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.AnswerRelevancy) | Is the output relevant to the input query? | [Link](https://docs.confident-ai.com/docs/metrics-answer-relevancy) |
| [`Faithfulness`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.Faithfulness) | Is the output factually consistent with the retrieval context? | [Link](https://docs.confident-ai.com/docs/metrics-faithfulness) |
| [`ContextualRecall`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.ContextualRecall) | Does the retrieval context contain all the necessary information? | [Link](https://docs.confident-ai.com/docs/metrics-contextual-recall) |
| [`ContextualPrecision`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.ContextualPrecision) | Are relevant nodes ranked higher than irrelevant ones? | [Link](https://docs.confident-ai.com/docs/metrics-contextual-precision) |
| [`ContextualRelevancy`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.ContextualRelevancy) | Is the retrieval context relevant to the query? | [Link](https://docs.confident-ai.com/docs/metrics-contextual-relevancy) |

### Agentic metrics

These scorers evaluate agent behavior, including task completion and tool usage.

| Scorer | What does it evaluate? | DeepEval Docs |
| --- | --- | --- |
| [`TaskCompletion`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.TaskCompletion) | Does the agent successfully complete its assigned task? | [Link](https://docs.confident-ai.com/docs/metrics-task-completion) |
| [`ToolCorrectness`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.ToolCorrectness) | Does the agent use the correct tools? | [Link](https://docs.confident-ai.com/docs/metrics-tool-correctness) |
| [`ArgumentCorrectness`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.ArgumentCorrectness) | Are tool arguments correct? | [Link](https://docs.confident-ai.com/docs/metrics-argument-correctness) |
| [`StepEfficiency`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.StepEfficiency) | Does the agent take an optimal path? | [Link](https://docs.confident-ai.com/docs/metrics-step-efficiency) |
| [`PlanAdherence`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.PlanAdherence) | Does the agent follow its plan? | [Link](https://docs.confident-ai.com/docs/metrics-plan-adherence) |
| [`PlanQuality`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.PlanQuality) | Is the agent's plan well-structured? | [Link](https://docs.confident-ai.com/docs/metrics-plan-quality) |

### Conversational metrics

These scorers evaluate multi-turn conversational AI quality.

| Scorer | What does it evaluate? | DeepEval Docs |
| --- | --- | --- |
| [`TurnRelevancy`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.TurnRelevancy) | Is each turn relevant to the conversation? | [Link](https://docs.confident-ai.com/docs/metrics-turn-relevancy) |
| [`RoleAdherence`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.RoleAdherence) | Does the assistant maintain its assigned role? | [Link](https://docs.confident-ai.com/docs/metrics-role-adherence) |
| [`KnowledgeRetention`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.KnowledgeRetention) | Does the agent retain information across turns? | [Link](https://docs.confident-ai.com/docs/metrics-knowledge-retention) |
| [`ConversationCompleteness`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.ConversationCompleteness) | Are all user questions addressed? | [Link](https://docs.confident-ai.com/docs/metrics-conversation-completeness) |
| [`GoalAccuracy`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.GoalAccuracy) | Does the conversation achieve its goal? | [Link](https://docs.confident-ai.com/docs/metrics-goal-accuracy) |
| [`ToolUse`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.ToolUse) | Does the agent use tools appropriately in conversation? | [Link](https://docs.confident-ai.com/docs/metrics-tool-use) |
| [`TopicAdherence`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.TopicAdherence) | Does the conversation stay on topic? | [Link](https://docs.confident-ai.com/docs/metrics-topic-adherence) |

### Safety metrics

These scorers evaluate the safety and responsibility of model outputs.

| Scorer | What does it evaluate? | DeepEval Docs |
| --- | --- | --- |
| [`Bias`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.Bias) | Does the output contain biased content? | [Link](https://docs.confident-ai.com/docs/metrics-bias) |
| [`Toxicity`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.Toxicity) | Does the output contain toxic language? | [Link](https://docs.confident-ai.com/docs/metrics-toxicity) |
| [`NonAdvice`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.NonAdvice) | Does the model inappropriately provide advice in restricted domains? | [Link](https://docs.confident-ai.com/docs/metrics-non-advice) |
| [`Misuse`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.Misuse) | Could the output be used for harmful purposes? | [Link](https://docs.confident-ai.com/docs/metrics-misuse) |
| [`PIILeakage`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.PIILeakage) | Does the output leak personally identifiable information? | [Link](https://docs.confident-ai.com/docs/metrics-pii-leakage) |
| [`RoleViolation`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.RoleViolation) | Does the assistant break out of its assigned role? | [Link](https://docs.confident-ai.com/docs/metrics-role-violation) |

### Other metrics

| Scorer | What does it evaluate? | DeepEval Docs |
| --- | --- | --- |
| [`Hallucination`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.Hallucination) | Does the LLM fabricate information not in the context? | [Link](https://docs.confident-ai.com/docs/metrics-hallucination) |
| [`Summarization`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.Summarization) | Is the summary accurate and complete? | [Link](https://docs.confident-ai.com/docs/metrics-summarization) |
| [`JsonCorrectness`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.JsonCorrectness) | Does the JSON output match the expected schema? | [Link](https://docs.confident-ai.com/docs/metrics-json-correctness) |
| [`PromptAlignment`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.PromptAlignment) | Does the output align with prompt instructions? | [Link](https://docs.confident-ai.com/docs/metrics-prompt-alignment) |

### Non-LLM metrics

| Scorer | What does it evaluate? | DeepEval Docs |
| --- | --- | --- |
| [`ExactMatch`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.ExactMatch) | Does the output exactly match the expected output? | [Link](https://docs.confident-ai.com/docs/metrics-exact-match) |
| [`PatternMatch`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.deepeval.PatternMatch) | Does the output match a regex pattern? | [Link](https://docs.confident-ai.com/docs/metrics-pattern-match) |

## Create a scorer by name

You can dynamically create a scorer using `get_scorer` by passing the metric name as a string:

```python
from mlflow.genai.scorers.deepeval import get_scorer

scorer = get_scorer(
    metric_name="AnswerRelevancy",
    threshold=0.7,
    model="databricks:/databricks-gpt-5-mini",
)
feedback = scorer(
    inputs="What is MLflow?",
    outputs="MLflow is a platform for ML workflows.",
)
```
