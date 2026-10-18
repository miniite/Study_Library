---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/review_queues/02_Flag_items_for_review"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/review-queues"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Collect structured human feedback with review queues - Flag items for review

[← Prerequisites + Create a review queue](<01_Prerequisites_Create_a_review_queu.md>) · [Manage review queues with the SDK →](<03_Manage_review_queues_with_the_SDK.md>) · section 2/4 of [Collect structured human feedback with review queues](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use MLflow review queues to route AI traces and dataset records to human reviewers who answer structured questions one item at a time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/review-queues](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/review-queues); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Flagging is how items enter a queue. You can flag two kinds of items: **traces** and **dataset records**. The starting point differs, but the review experience that follows is identical.

There are two ways to get items in front of a reviewer:

- **Flag to a reviewer**: assign selected items to one or more people, and each gets a personal queue automatically, with no separate setup. The personal queue inherits every question in the experiment.
- **Add to a shared queue**: send items to a queue you [created](#create-a-review-queue), which asks its own selected questions.

### Flag traces

From the **Traces** tab, select the traces you want reviewed and choose **Flag for review** from the **Actions** menu.

Choose where the traces go: an existing queue, a specific reviewer, or a new queue you create on the spot.

![Flag for review, pick a destination](<../../_media/06_flag_for_review_modal_951e55_f14c16.png>)

### Flag dataset records

From the **Datasets** tab, open a dataset, select the records you want reviewed, and choose **Flag for review**.

Assign the selected records to one or more reviewers. Each reviewer gets a personal queue holding those records, so they can curate expectations (ground-truth answers) for them.

![Assign dataset records to reviewers](<../../_media/14_dataset_flag_for_review_cf0950_a163c1.png>)

## Manage questions

Select **Manage questions** on the **Reviews** tab to open the experiment's question library, the one place where you create, edit, and delete questions. Because questions live at the experiment level rather than inside a single queue, the library is shared: a question can be reused across many queues, and editing it updates every queue that uses it. Before you delete a question, the library shows which queues currently use it.

## Review items as a reviewer

Reviewers work through their assigned items one at a time. The focused review view puts the item's content on the left and the queue's questions on the right, with a progress bar and previous / next controls to move through the backlog. Reviewers can open the full item when they need more context. The same surface handles both traces and dataset records, so only the content on the left differs.

![Focused review experience](<../../_media/10_focused_review_51f8d5_3ae533.png>)

As a reviewer answers each question, the answer is saved back onto the item (as an assessment on a trace, or as a curated expectation on a dataset record), so the results flow into your evaluation workflows automatically.

## Monitor progress

Each queue lists its items with their content, review status, and when they were added. Filter by **Needs review** or **Completed** to see what is left, and select **Start review** to begin.

![Queue detail with items to review](<../../_media/09_queue_detail_042c0e_63f0e4.png>)

As reviewers submit answers, items flip from **Needs review** to **Reviewed** and the queue's counts update in real time, so you always know how far along a review effort is.

![Queue with mixed review status](<../../_media/12_queue_mixed_status_db3f0e_9450b0.png>)
