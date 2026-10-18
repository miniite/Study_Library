---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ragas/02_Available_RAGAS_scorers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/ragas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RAGAS scorers - Available RAGAS scorers

[← Requirements](<01_Requirements.md>) · [Create a scorer by name →](<03_Create_a_scorer_by_name.md>) · section 2/3 of [RAGAS scorers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Use RAGAS scorers with MLflow to evaluate retrieval quality, answer generation, agent behavior, and text similarity in your agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/ragas](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/ragas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### RAG metrics

These scorers evaluate retrieval quality and answer generation in retrieval-augmented generation (RAG) applications.

| Scorer | What does it evaluate? | RAGAS Docs |
| --- | --- | --- |
| [`ContextPrecision`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.ContextPrecision) | Are relevant retrieved documents ranked higher than irrelevant ones? | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_precision/) |
| [`ContextUtilization`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.ContextUtilization) | How effectively is the retrieved context being used in the answer? | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_precision/?h=contextutili#context-utilization) |
| [`NonLLMContextPrecisionWithReference`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.NonLLMContextPrecisionWithReference) | Non-LLM version of context precision using reference answers. | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_precision/#non-llm-based-context-precision/) |
| [`ContextRecall`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.ContextRecall) | Does the retrieval context contain all information needed to answer the query? | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_recall/) |
| [`NonLLMContextRecall`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.NonLLMContextRecall) | Non-LLM variant of context recall using reference answers. | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_recall/) |
| [`ContextEntityRecall`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.ContextEntityRecall) | Are entities from the expected answer present in the retrieved context? | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_entities_recall/) |
| [`NoiseSensitivity`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.NoiseSensitivity) | How sensitive is the model to irrelevant information in the context? | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/noise_sensitivity/) |
| [`AnswerRelevancy`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.AnswerRelevancy) | How relevant is the generated answer to the input query? | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/answer_relevance/) |
| [`Faithfulness`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.Faithfulness) | Is the output factually consistent with the retrieval context? | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/faithfulness/) |
| [`AnswerAccuracy`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.AnswerAccuracy) | How accurate is the answer compared to ground truth? | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/nvidia_metrics/#answer-accuracy) |
| [`ContextRelevance`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.ContextRelevance) | How relevant is the retrieved context to the input query? | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/nvidia_metrics/#context-relevance) |
| [`ResponseGroundedness`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.ResponseGroundedness) | Is the response grounded in the provided context? | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/nvidia_metrics/#response-groundedness) |

### Agent and tool use metrics

These scorers evaluate agent behavior, including tool invocation accuracy and goal achievement.

| Scorer | What does it evaluate? | RAGAS Docs |
| --- | --- | --- |
| [`TopicAdherence`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.TopicAdherence) | Does the agent stay on topic during conversation? | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/agents/#topic-adherence) |
| [`ToolCallAccuracy`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.ToolCallAccuracy) | Are the correct tools called with appropriate parameters? | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/agents/#tool-call-accuracy) |
| [`ToolCallF1`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.ToolCallF1) | F1 score for tool call prediction. | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/agents/#tool-call-f1) |
| [`AgentGoalAccuracyWithReference`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.AgentGoalAccuracyWithReference) | Does the agent achieve its goal? Compared against a reference answer. | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/agents/?h=agentgoalaccuracywithreference#with-reference) |
| [`AgentGoalAccuracyWithoutReference`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.AgentGoalAccuracyWithoutReference) | Does the agent achieve its goal? Evaluated without a reference answer. | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/agents/?h=agentgoalaccuracywithoutreference#without-reference) |

### Natural language comparison

These scorers compare generated text against expected output using both semantic and deterministic methods.

| Scorer | What does it evaluate? | RAGAS Docs |
| --- | --- | --- |
| [`FactualCorrectness`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.FactualCorrectness) | Is the output factually correct compared to the expected answer? | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/factual_correctness/) |
| [`SemanticSimilarity`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.SemanticSimilarity) | Semantic similarity between the output and the expected answer. | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/semantic_similarity/) |
| [`NonLLMStringSimilarity`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.NonLLMStringSimilarity) | String similarity between the output and the expected answer. | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/traditional/#non-llm-string-similarity) |
| [`BleuScore`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.BleuScore) | BLEU score for text comparison. | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/traditional/#bleu-score) |
| [`ChrfScore`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.ChrfScore) | CHRF score for text comparison. | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/traditional/#chrf-score) |
| [`RougeScore`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.RougeScore) | ROUGE score for text comparison. | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/traditional/#rouge-score) |
| [`StringPresence`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.StringPresence) | Is a specific string present in the output? | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/traditional/#string-presence) |
| [`ExactMatch`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.ExactMatch) | Does the output exactly match the expected output? | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/traditional/#exact-match) |

### General purpose

These scorers provide flexible, customizable evaluation logic.

| Scorer | What does it evaluate? | RAGAS Docs |
| --- | --- | --- |
| [`AspectCritic`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.AspectCritic) | Evaluates specific aspects of the output using an LLM. | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/aspect_critic/) |
| [`DiscreteMetric`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.DiscreteMetric) | Custom discrete metric with flexible scoring logic. | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/general_purpose/#simple-criteria-scoring) |
| [`RubricsScore`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.RubricsScore) | Scores output based on predefined rubrics. | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/general_purpose/#rubrics-based-criteria-scoring) |
| [`InstanceSpecificRubrics`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.InstanceSpecificRubrics) | Scores output based on instance-specific rubrics. | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/general_purpose/#instance-specific-rubrics-criteria-scoring) |

### Other tasks

| Scorer | What does it evaluate? | RAGAS Docs |
| --- | --- | --- |
| [`SummarizationScore`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ragas.SummarizationScore) | Quality of text summarization. | [Link](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/summarization_score/) |
