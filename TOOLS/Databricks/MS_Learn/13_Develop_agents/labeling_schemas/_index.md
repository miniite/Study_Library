---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/labeling_schemas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-schemas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage labeling schemas

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-schemas)

<!-- explainer:start -->
> **From Microsoft Learn** - Labeling schemas define the questions domain experts answer in the MLflow Review App, giving you structured, consistent feedback for evaluating your agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-schemas](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-schemas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Labeling schemas define the specific questions that domain experts answer when labeling existing traces in the Review App. They structure the feedback collection process, ensuring consistent and relevant information for evaluating your agent.

Labeling schemas apply only when using the Review App to [label existing traces](<../label_existing_traces/_index.md>). They are not used for vibe checks in the [Review App Chat UI](<../live_app_testing.md>).

Note

For new human-review workflows, Azure Databricks recommends [review queues](<../review_queues/_index.md>) (Beta), which combine question definition and reviewer assignment into a single focused workflow.

## Sections (read in order)

1. [How labeling schemas work + Labeling schemas for built-in LLM judges](<01_How_labeling_schemas_work_Labeling.md>)
2. [Create custom labeling schemas](<02_Create_custom_labeling_schemas.md>)
3. [Manage labeling schemas](<03_Manage_labeling_schemas.md>)
4. [Input types for custom schemas](<04_Input_types_for_custom_schemas.md>)
5. [Complete examples](<05_Complete_examples.md>)
