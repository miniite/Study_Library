---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/track_prompts_app_versions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/track-prompts-app-versions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track prompt versions alongside application versions

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/track-prompts-app-versions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to integrate prompts from the MLflow Prompt Registry into your agents and automatically track lineage with LoggedModels
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/track-prompts-app-versions](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/track-prompts-app-versions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This guide shows you how to integrate prompts from the MLflow Prompt Registry into your agents while tracking both prompt and application versions together. When you use [`mlflow.set_active_model()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html?highlight=set_active#mlflow.set_active_model) with prompts from the registry, MLflow automatically creates lineage between your prompt versions and application versions.

This guide covers the following steps:

- Load and use prompts from the MLflow Prompt Registry in your application.
- Track application versions using `LoggedModels`.
- View automatic lineage between prompt versions and application versions.
- Update prompts and see how changes flow through to your application.

All of the code on this page is included in the [example notebook](#example-notebook).

## Sections (read in order)

1. [Prerequisites + Step 1: Create a prompt in the registry](<01_Prerequisites_Step_1_Create_a_prom.md>)
2. [Step 2: Create an application with versioning enabled that uses the prompt](<02_Step_2_Create_an_application_with.md>)
3. [Step 4: Update the prompt and track the change](<03_Step_4_Update_the_prompt_and_track.md>)
4. [Step 5: Use the updated prompt in your application](<04_Step_5_Use_the_updated_prompt_in_y.md>)
5. [Next steps: Evaluate prompt versions](<05_Next_steps_Evaluate_prompt_version.md>)
