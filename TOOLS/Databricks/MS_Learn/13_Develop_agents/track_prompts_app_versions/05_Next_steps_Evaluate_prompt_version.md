---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/track_prompts_app_versions/05_Next_steps_Evaluate_prompt_version"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/track-prompts-app-versions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track prompt versions alongside application versions - Next steps: Evaluate prompt versions

[← Step 5: Use the updated prompt in your application](<04_Step_5_Use_the_updated_prompt_in_y.md>) · [overview ↑](<_index.md>) · section 5/5 of [Track prompt versions alongside application versions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to integrate prompts from the MLflow Prompt Registry into your agents and automatically track lineage with LoggedModels
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/track-prompts-app-versions](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/track-prompts-app-versions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Now that you've tracked different versions of your prompts and applications, you can systematically evaluate which prompt versions perform best. MLflow's evaluation framework allows you to compare multiple prompt versions side-by-side using LLM judges and custom metrics.

To learn how to evaluate the quality of different prompt versions, see [evaluate prompts](<../evaluate_prompts/_index.md>). This guide shows you how to:

- Run evaluations on different prompt versions.
- Compare results across versions using the evaluation UI.
- Use both built-in LLM judges and custom metrics.
- Make data-driven decisions about which prompt version to deploy.

By combining prompt versioning with evaluation, you can iteratively improve your prompts with confidence, knowing exactly how each change impacts quality metrics.
