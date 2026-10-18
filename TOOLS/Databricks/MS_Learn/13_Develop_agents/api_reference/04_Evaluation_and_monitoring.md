---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/api_reference/04_Evaluation_and_monitoring"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow API Reference - Evaluation and monitoring

[← Tracing](<03_Tracing.md>) · [Evaluation datasets →](<05_Evaluation_datasets.md>) · section 4/9 of [MLflow API Reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Complete API reference for MLflow 3's GenAI capabilities with direct links to official documentation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Core evaluation SDK

Core APIs for offline evaluation and production monitoring:

- [`mlflow.genai.evaluate()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.evaluate) - Evaluation harness to orchestrate offline evaluation with scorers and datasets
- [`mlflow.genai.to_predict_fn()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.to_predict_fn) - Convert model output to standardized prediction function format
- [`mlflow.genai.Scorer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.Scorer) - Custom scorer class for object-oriented implementation with state management
- [`mlflow.genai.scorer()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorer) - Scorer decorator for scorer creation and evaluation logic

### Built-in scorers

Quality assessment scorers ready for immediate use. See [Built-in LLM judges](<../judges.md>) for what each one evaluates.

**Single-turn scorers:**

- [`mlflow.genai.scorers.Safety`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Safety) - Content safety evaluation
- [`mlflow.genai.scorers.Correctness`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Correctness) - Answer accuracy assessment
- [`mlflow.genai.scorers.RelevanceToQuery`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.RelevanceToQuery) - Query relevance scoring
- [`mlflow.genai.scorers.Guidelines`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Guidelines) - Custom guideline compliance
- [`mlflow.genai.scorers.ExpectationsGuidelines`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ExpectationsGuidelines) - Guideline evaluation with expectations
- [`mlflow.genai.scorers.RetrievalGroundedness`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.RetrievalGroundedness) - RAG grounding assessment
- [`mlflow.genai.scorers.RetrievalRelevance`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.RetrievalRelevance) - Retrieved context relevance
- [`mlflow.genai.scorers.RetrievalSufficiency`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.RetrievalSufficiency) - Context sufficiency evaluation

**Tool-call scorers:**

- [`mlflow.genai.scorers.ToolCallCorrectness`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ToolCallCorrectness) - Correct tool calls and arguments for the request
- [`mlflow.genai.scorers.ToolCallEfficiency`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ToolCallEfficiency) - Efficient, non-redundant tool usage

**Multi-turn (conversation) scorers:**

- [`mlflow.genai.scorers.ConversationCompleteness`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ConversationCompleteness) - All user questions addressed across the conversation
- [`mlflow.genai.scorers.UserFrustration`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.UserFrustration) - User frustration detection and resolution
- [`mlflow.genai.scorers.KnowledgeRetention`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.KnowledgeRetention) - Retention of information from earlier turns
- [`mlflow.genai.scorers.ConversationalGuidelines`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ConversationalGuidelines) - Guideline compliance across the conversation
- [`mlflow.genai.scorers.ConversationalRoleAdherence`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ConversationalRoleAdherence) - Adherence to the assigned role
- [`mlflow.genai.scorers.ConversationalSafety`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ConversationalSafety) - Safe responses throughout the conversation
- [`mlflow.genai.scorers.ConversationalToolCallEfficiency`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ConversationalToolCallEfficiency) - Efficient tool usage across the conversation

**Helpers:**

- [`mlflow.genai.scorers.get_all_scorers()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.get_all_scorers) - Retrieve all built-in scorers

### Production monitoring scorer lifecycle SDK

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Scorer lifecycle management for continuous quality tracking in production:

#### Scorer instance methods

- [`Scorer.register()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.Scorer.register) - Register custom scorer with server
- [`Scorer.start()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.Scorer.start) - Begin online evaluation with sampling
- [`Scorer.update()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.Scorer.update) - Modify sampling configuration
- [`Scorer.stop()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.Scorer.stop) - Stop online evaluation

#### Scorer registry functions

- [`mlflow.genai.scorers.get_scorer()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.get_scorer) - Retrieve registered scorer by name
- [`mlflow.genai.scorers.list_scorers()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.list_scorers) - List all registered scorers
- [`mlflow.genai.scorers.delete_scorer()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.delete_scorer) - Delete registered scorers by name

#### Scorer properties

- [`Scorer.sample_rate`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.Scorer.sample_rate) - Current sampling rate (0.0-1.0)
- [`Scorer.filter_string`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.Scorer.filter_string) - Current trace filter

#### Configuration classes

- [`mlflow.genai.ScorerSamplingConfig`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.ScorerSamplingConfig) - Sampling configuration data class

### Assessment entities

Data structures for storing evaluation results and feedback:

- [`mlflow.entities.Assessment`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Assessment) - Evaluation result container
- [`mlflow.entities.AssessmentError`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.AssessmentError) - Assessment error details
- [`mlflow.entities.AssessmentSource`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.AssessmentSource) - Source of the assessment
- [`mlflow.entities.AssessmentSourceType`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.AssessmentSourceType) - Assessment source type enum
- [`mlflow.entities.Expectation`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Expectation) - Expected ground truth outcome
- [`mlflow.entities.Feedback`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Feedback) - Scorer output with value and rationale
