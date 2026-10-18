---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/review_queues"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/review-queues"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Collect structured human feedback with review queues

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/review-queues)

<!-- explainer:start -->
> **From Microsoft Learn** - Use MLflow review queues to route AI traces and dataset records to human reviewers who answer structured questions one item at a time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/review-queues](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/review-queues); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Review queues are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). A workspace admin turns them on from [Manage previews](<../../25_Administration/manage_previews.md>) by enabling **MLflow Review Queues**. If you do not see review queues in your workspace, contact your Azure Databricks account team.

Give human feedback on AI output using review queues to improve AI quality. Review queues give reviewers a structured, sequential backlog of questions to answer, so feedback stays consistent as the number of items grows.

Azure Databricks recommends review queues for new human-review workflows. They bring together the structured questions you would define with [labeling schemas](<../labeling_schemas/_index.md>) and the reviewer coordination of [labeling sessions](<../labeling_sessions/_index.md>) into a single, focused review experience.

You can review two kinds of items:

- **Traces**: the requests and responses your app produced.
- **Dataset records**: the inputs and expectations in an [evaluation dataset](<../eval_datasets/_index.md>), for example, to have a human curate ground-truth answers.

## Sections (read in order)

1. [Prerequisites + Create a review queue](<01_Prerequisites_Create_a_review_queu.md>)
2. [Flag items for review](<02_Flag_items_for_review.md>)
3. [Manage review queues with the SDK](<03_Manage_review_queues_with_the_SDK.md>)
4. [Permissions](<04_Permissions.md>)
