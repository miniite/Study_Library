---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_app/10_Additional_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Evaluate and improve an agent - Additional resources

[← Step 9: Continue iterating](<09_Step_9_Continue_iterating.md>) · [overview ↑](<_index.md>) · section 10/10 of [Tutorial: Evaluate and improve an agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Evaluate and improve an agent in MLflow using evaluation datasets and LLM judges to assess quality, detect regressions, and compare app versions with `mlflow.genai.evaluate()`.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Build evaluation datasets](<../build_eval_dataset/_index.md>) - Prepare data for consistent evaluation runs
- [Evaluate conversations](<../evaluate_conversations/_index.md>) - Assess multi-turn conversations with specialized scorers
- [Conversation simulation](<../conversation_simulation/_index.md>) - Generate synthetic conversations to test your agent with diverse scenarios
- [Create custom LLM judges](<../custom_judge.md>) - Further customize the LLM judges used in this guide
- [Align judges with human feedback](<../align_judges/_index.md>) - Improve judge accuracy by 30-50% to match your team's standards
- [Create custom code scorers](<../custom_scorers.md>) - Evaluate your app with deterministic code-based scorers
- [Set up production monitoring](<../production_monitoring/_index.md>) - Use the same scorers to monitor quality in production
- [Track app and prompt versions](<../track_prompts_app_versions/_index.md>) - Track application and prompt versions with MLflow.
- [Evaluation Harness](<../eval_harness/_index.md>) - Comprehensive reference for [`mlflow.genai.evaluate()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.evaluate)
- [Scorers](<../scorers.md>) - Deep dive into how scorers assess quality
- [Evaluation Datasets](<../eval_datasets/_index.md>) - Learn about versioned datasets for consistent testing

**Next step:** [Scorers and LLM judges](<../scorers.md>)
