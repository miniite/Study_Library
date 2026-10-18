---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/review_queues/04_Permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/review-queues"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Collect structured human feedback with review queues - Permissions

[← Manage review queues with the SDK](<03_Manage_review_queues_with_the_SDK.md>) · [overview ↑](<_index.md>) · section 4/4 of [Collect structured human feedback with review queues](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Use MLflow review queues to route AI traces and dataset records to human reviewers who answer structured questions one item at a time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/review-queues](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/review-queues); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Review-queue access is governed by the reviewer's permission on the **experiment** that owns the queue. There are no separate per-queue grants.

| To… | A reviewer needs… |
| --- | --- |
| Open a queue and answer its questions | **Can Read** on the experiment (and to be the queue's assigned reviewer). |
| Flag items into a queue (traces or dataset records) | **Can Edit** on the experiment. |
| Create a queue, or add or remove reviewers | **Can Edit** on the experiment (for a queue you own) or **Can Manage**. |
| Delete a queue or remove its items | **Can Manage**, or **Can Edit** on a custom queue you own. |

Reviewers who only need to *do the reviewing* just need to be assigned to the queue; setting up and administering queues requires **Can Edit** (or **Can Manage**) on the experiment. All of these are enforced on the server for every action, and the UI only hides affordances a reviewer can't use.

## Additional resources

- [Human feedback in MLflow](<../human_feedback.md>) - Overview of how MLflow captures human feedback as assessments.
- [Capture feedback and expectations with existing traces](<../label_existing_traces/_index.md>) - The Review App approach to expert labeling.
- [Create and manage labeling schemas](<../labeling_schemas/_index.md>) - Define the questions reviewers answer in the Review App labeling flow.
- [Create and manage labeling sessions](<../labeling_sessions/_index.md>) - Organize expert review of traces with the Review App.

**Next step:** [Test an agent with the Chat UI](<../live_app_testing.md>)
