---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/human_feedback"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Collect feedback and build datasets

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/)

<!-- explainer:start -->
> **From Microsoft Learn** - Capture human feedback and ground-truth expectations directly on your agent traces, and turn a trace into an evaluation test case in a few clicks. Developers, domain experts, and end users each have a way to contribute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tip

Using a coding agent? Paste this prompt:

```
Read the documentation at https://docs.databricks.com/aws/en/mlflow3/genai/human-feedback and set up human feedback collection and evaluation datasets for my agent.
```

Optionally, install [mlflow/skills](https://github.com/mlflow/skills) for a deeper integration with MLflow.

Human judgment — ratings, comments, and ground-truth expectations from developers, users, and domain experts — is what keeps evaluation aligned with what "good" actually means for your app. In MLflow you record that judgment directly on a trace, and a trace that carries a ground-truth expectation becomes a ready-made test case for [automated evaluation](<eval_harness/_index.md>).

## Quick overview: turn a trace into a test case

1. In the **Traces** tab, click a trace to open it.
2. Click **Assess**, then **Add expectation** to record the correct answer (ground truth). The expectation is stored on the trace, alongside its inputs, outputs, and any other feedback.
3. Click **Add to dataset** to add the trace — with its expectation — to an [evaluation dataset](<eval_datasets/_index.md>).



That trace is now a test case: you captured the expected answer on a real interaction and promoted it to a dataset you can evaluate future versions against. Because the feedback lives on the trace, anyone who reviews traces — not just the developer — can do this without leaving the trace UI.

## Who leaves feedback

Feedback comes in two forms — **feedback** evaluates the app's actual output (was the response good?), and an **expectation** defines the correct, ground-truth output. Each source of judgment has its own mechanism.

### Developers

Annotate traces as you build, to track quality notes and mark examples for regression testing. See [Label traces as a developer](<dev_annotations/_index.md>).

### Domain experts

Engage subject-matter experts through the Review App to define what a high-quality response looks like and to align LLM judges with your business requirements. There are two approaches: [Test an agent with the Chat UI](<live_app_testing.md>) or [Enable experts and collaborators to label traces](<label_existing_traces/_index.md>).

Note

For new human-review workflows, Azure Databricks recommends [review queues](<review_queues/_index.md>) (Beta), which route traces and dataset records to reviewers one item at a time.

### End users

Capture feedback from users of your deployed app to surface problematic queries and preserve successful interactions. See [Enrich traces: tags, context, and feedback](<enrich_traces/_index.md>).

## Next steps

- [Enable experts and collaborators to label traces](<label_existing_traces/_index.md>) - Bring in domain experts and collaborators to label traces.
- [Building MLflow evaluation datasets](<build_eval_dataset/_index.md>) - Package labeled traces and expectations into a dataset.
- [Evaluate and improve](<eval_monitor.md>) - Evaluate and improve your app against the datasets you build.
