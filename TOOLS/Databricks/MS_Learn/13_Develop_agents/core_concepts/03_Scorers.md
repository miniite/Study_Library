---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/core_concepts/03_Scorers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/concepts/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for agent observability - Scorers

[← Assessments: feedback and expectations](<02_Assessments_feedback_and_expectati.md>) · [Evaluation datasets and runs →](<04_Evaluation_datasets_and_runs.md>) · section 3/4 of [Core concepts for agent observability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - The conceptual model behind agent observability and quality, including its components and how they connect in the quality loop. These components include traces, spans, sessions, scorers, evaluation datasets and runs, human feedback, and production monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/concepts/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/concepts/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A **scorer** is a function that evaluates a trace and returns a feedback assessment. Every scorer follows the same contract: receive a trace → extract relevant fields → evaluate → return `Feedback`. The same scorer works in offline evaluation and in live production monitoring — you write quality logic once and it applies everywhere.

### Types of scorers

| Type | How it evaluates | Use when |
| --- | --- | --- |
| **Built-in LLM judges** ([`mlflow.genai.scorers.*`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#module-mlflow.genai.scorers)) | Pre-built LLM-powered evaluators for common dimensions: correctness, relevance, safety, groundedness, guideline adherence, and more. | You want immediate quality coverage without writing custom code. |
| **Custom LLM judges** | An LLM judge with a custom evaluation prompt and scoring rubric you define. | Built-in judges don't cover your domain-specific criteria, or you need fine-grained scoring (numeric grades, custom categories). |
| **Code-based scorers** | A deterministic Python function — exact match, format validation, latency checks, business rules. | You need precise, reproducible logic that doesn't require a language model. |

### Judges vs. scorers

**Judges** (for example, [`mlflow.genai.judges.is_correct`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.judges.is_correct)) evaluate text based on specific criteria — but they don't know how to read a trace. **Scorers** are the adapters: they extract the relevant fields from a trace (request, response, retrieved context, …) and pass them to a judge or to custom logic. When you use a built-in judge directly in `scorers=[Correctness()]`, MLflow wraps it in a scorer automatically.

**Related:** [Scorers overview](<../scorers.md>) · [Built-in judges](<../judges.md>) · [Custom LLM judges](<../custom_judge.md>) · [Code-based scorers](<../custom_scorers.md>)

---
