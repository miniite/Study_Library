---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/review_queues/01_Prerequisites_Create_a_review_queu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/review-queues"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Collect structured human feedback with review queues - Prerequisites + Create a review queue

[← overview](<_index.md>) · [Flag items for review →](<02_Flag_items_for_review.md>) · section 1/4 of [Collect structured human feedback with review queues](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use MLflow review queues to route AI traces and dataset records to human reviewers who answer structured questions one item at a time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/review-queues](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/review-queues); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- An [MLflow Experiment](<../core_concepts/_index.md>) with the items you want reviewed: [traces](<../overview.md>) logged from your agent, or records in an [evaluation dataset](<../eval_datasets/_index.md>).
- **Can Edit** on the experiment to flag items and create queues. Reviewers who only answer questions need **Can Read** and to be assigned to the queue. See [Permissions](#permissions) for the full breakdown.
- Reviewers who do not have workspace access must be provisioned in your Azure Databricks account. See [User and group management](<../../25_Administration/scim.md>).

Every experiment has a **Reviews** tab. When no queues exist yet, it shows an empty state with a **New queue** button.

To create a queue:

1. Open the **Reviews** tab in your experiment and click **New queue**.
2. Give the queue a name and assign one or more reviewers.
3. Select the questions reviewers should answer. A queue uses a subset of the experiment's [questions](#define-the-questions), so different queues can ask different things. A live preview shows exactly what each reviewer will see.

![Create a review queue](<../../_media/07_create_queue_modal_5d1039_8b2839.png>)

### Define the questions

Questions are what you ask reviewers to answer about each item. They are defined once at the experiment level and shared across queues: questions are separate objects from queues, and each queue selects the subset it needs. Editing a question updates it everywhere it is used.

A review question has:

- **Title**: the short prompt the reviewer sees (for example, "Is the response factually correct?").
- **Instruction** (optional): longer guidance shown alongside the question.
- **Type**: whether the question captures *feedback* or an *expectation*. See [Feedback vs. expectation](#feedback-vs-expectation).
- **Answer format**: how the reviewer responds. See [Answer formats](#answer-formats).
- **Comment** (optional): let reviewers add a free-text comment alongside their answer.

![Add a question with a live preview](<../../_media/03_add_question_8bda96_c0065f.png>)

#### Feedback vs. expectation

Every question is either a **feedback** question or an **expectation** question. This choice determines what the reviewer provides and where their answer is written:

- **Feedback**: the reviewer's judgment of an item over a bounded set of choices, such as a pass/fail rating or a quality score. Feedback answers are written back as assessments on the trace, ready to use when you evaluate quality or align LLM judges.
- **Expectation**: a ground-truth answer the reviewer supplies, such as the ideal response for a given input. Expectation answers are written back as expectations: onto the trace, or onto the record's expectations when the item is a dataset record.

Note

Feedback questions apply only to traces. Dataset records take only expectation questions, because a record holds a single ground-truth value per field. If you flag dataset records to a queue, make sure it includes expectation questions.

#### Answer formats

Each question uses one answer format:

- **Pass / Fail**: a two-choice toggle with labels you set (defaults to Pass and Fail).
- **Categorical**: a fixed set of options (up to 60), as single-select or multi-select.
- **Numeric**: a number, with optional minimum and maximum bounds.
- **Text**: a free-form text answer, with an optional maximum length.
