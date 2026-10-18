---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_define_quality"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/evaluate-define-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Define “quality”: Evaluation sets

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/evaluate-define-quality)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about creating evaluation sets for your RAG application to define and assess a chain's quality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/evaluate-define-quality](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/evaluate-define-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes evaluation sets and how they help ensure the quality of your application.

## What is an evaluation set?

To measure quality, Databricks recommends creating a human-labeled evaluation set. An evaluation set is a curated, representative set of queries, along with ground-truth answers and (optionally) the correct supporting documents that should be retrieved. Human input is crucial in this process, as it ensures that the evaluation set accurately reflects the expectations and requirements of the end-users.

Curating human labels can be a time-consuming process. You can get started by creating an evaluation set that only includes questions, and add the ground truth responses over time. [Agent Evaluation](<eval_monitor.md>) can assess your chain's quality without ground truth, although, if ground truth is available, it computes additional metrics such as answer correctness.

## Elements of a good evaluation set

A good evaluation set has the following characteristics:

- **Representative:** Accurately reflects the variety of requests the application will encounter in production.
- **Challenging:** The set should include difficult and diverse cases to effectively test the model's capabilities. Ideally, it includes adversarial examples such as questions attempting prompt injection or questions attempting to generate inappropriate responses from LLM.
- **Continually updated:** The set must be periodically updated to reflect how the application is used in production, the changing nature of the indexed data, and any changes to the application requirements.

Databricks recommends at least 30 questions in your evaluation set, and ideally 100 - 200. The best evaluation sets will grow over time to contain 1,000s of questions.

## Training, testing, and validation sets

To avoid overfitting, Databricks recommends splitting your evaluation set into training, test, and validation sets:

- **Training set:** ~70% of the questions. Used for an initial pass to evaluate every experiment to identify the highest potential ones.
- **Test set:** ~20% of the questions. Used for evaluating the highest performing experiments from the training set.
- **Validation set:** ~10% of the questions. Used for a final validation check before deploying an experiment to production.

Agent Evaluation helps you create an evaluation set by providing a web-based chat interface for your stakeholders to provide feedback on the application's outputs. The chain's outputs and the stakeholder feedback are saved in Delta Tables, which can then be curated into an evaluation set. Learn more about iteratively evaluating and improving your app in [Agent development lifecycle](<concepts/_index.md>).
