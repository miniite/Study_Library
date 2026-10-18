---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/prompt_version_mgmt"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage your agent's prompts

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/)

<!-- explainer:start -->
> **From Microsoft Learn** - Manage your GenAI agent prompts as versioned artifacts. Register, version, evaluate, deploy, and automatically optimize prompts alongside your application versions using the MLflow Prompt Registry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tip

Using a coding agent? Paste this prompt:

```
Read the documentation at https://docs.databricks.com/aws/en/mlflow3/genai/prompt-version-mgmt and set up prompt versioning and optimization for my agent with the MLflow Prompt Registry.
```

Optionally, install [mlflow/skills](https://github.com/mlflow/skills) for a deeper integration with MLflow.

Prompts are the core of your agent. The MLflow Prompt Registry lets you manage prompts as versioned artifacts — register prompts, track versions across deployments, evaluate prompt quality, and automatically optimize prompts for better performance. By treating prompts as first-class artifacts alongside your agent code, you can iterate confidently and ensure every prompt change is tracked and measurable.

## Prompt management capabilities

- **[Prompt Registry](<prompt_registry.md>)** — Store and version your prompts as reusable artifacts in MLflow.
- **[Create and edit prompts](<create_and_edit_prompts/_index.md>)** — Register new prompts and edit existing versions directly from the UI or programmatically.
- **[Use prompts in deployed applications](<use_prompts_in_deployed_apps.md>)** — Load and serve versioned prompts in your deployed agent.
- **[Evaluate and compare prompt versions](<evaluate_prompts/_index.md>)** — Score different prompt versions against each other to identify the best performer.
- **[Track prompt versions alongside application versions](<track_prompts_app_versions/_index.md>)** — Link each deployed app version to its corresponding prompt version for full reproducibility.
- **[Automatically optimize prompts](<automatically_optimize_prompts.md>)** — Use MLflow's optimization tools to refine prompts automatically based on evaluation results.

## Next steps

- **Get started**: [Prompt Registry](<prompt_registry.md>) — Set up the registry and register your first prompt
- **Improve quality**: [Automatically optimize prompts](<automatically_optimize_prompts.md>) — Learn how to refine prompts using MLflow's optimization pipeline
