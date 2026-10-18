---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/label_existing_traces/01_When_to_label_existing_traces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable experts and collaborators to label traces - When to label existing traces

[← overview](<_index.md>) · [Prerequisites →](<02_Prerequisites.md>) · section 1/8 of [Enable experts and collaborators to label traces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Use the MLflow Review App to have domain experts review and label existing agent traces, collecting structured feedback and ground-truth expectations for evaluation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Ask experts to review existing interactions with your app to provide [feedback](<../dev_annotations/_index.md>) and [expectations](<../dev_annotations/_index.md>).

Use the Review App to:

- Understand what high-quality, correct responses look like for specific queries
- Collect input to align LLM judges with your business requirements
- Create evaluation datasets from production traces

### Identify traces for expert review

Before creating a labeling session, identify traces that would benefit from expert review. Focus on cases requiring human judgment:

- Traces with ambiguous or borderline quality
- Edge cases not covered by automated judges
- Examples where automated metrics disagree with expected quality
- Representative samples of different user interaction patterns

You can filter traces in the MLflow UI by status, tags, or time range. For programmatic selection with advanced filters, see [Query traces via SDK](<../query_via_sdk/_index.md>).
