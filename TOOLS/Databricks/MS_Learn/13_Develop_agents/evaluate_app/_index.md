---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_app"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Evaluate and improve an agent

**Learn page, split into 10 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app)

<!-- explainer:start -->
> **From Microsoft Learn** - Evaluate and improve an agent in MLflow using evaluation datasets and LLM judges to assess quality, detect regressions, and compare app versions with `mlflow.genai.evaluate()`.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Evaluation datasets let you measure an agent's quality, identify issues, and verify that improvements work without introducing regressions. This tutorial walks through evaluating and iteratively improving an email generation app that uses retrieval-augmented generation (RAG).

This guide steps you through evaluating an email generation app that uses Retrieval-Augmented Generation (RAG). The app simulates retrieving customer information from a database and generates personalized follow-up emails based on the retrieved information.

For a shorter introduction to evaluation, see [Evaluate and improve](<../eval_monitor.md>).

This tutorial includes the following steps:

- Create [evaluation datasets](<../eval_datasets/_index.md>) from real usage data.
- Evaluate quality with MLflow's [LLM judges](<../scorers.md>) using the [evaluation harness](<../eval_harness/_index.md>).
- Interpret results to identify quality issues.
- Improve your app based on evaluation results.
- Compare versions to verify improvements worked and did not cause regressions.

The tutorial uses traces from a deployed app to create the evaluation dataset, but the same workflow applies no matter how you created your evaluation dataset. For other approaches to creating an evaluation dataset, see [Building MLflow evaluation datasets](<../build_eval_dataset/_index.md>). For information about tracing, see [Tracing overview](<../overview.md>).

![Offline monitoring workflow diagram](<../../_media/offline_eval_9dcbb1_28c3d6.png>)

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Step 1: Create your application](<02_Step_1_Create_your_application.md>)
3. [Step 2: Simulate production traffic](<03_Step_2_Simulate_production_traffic.md>)
4. [Step 3: Create evaluation dataset](<04_Step_3_Create_evaluation_dataset.md>)
5. [Step 4: Run evaluation with LLM judges](<05_Step_4_Run_evaluation_with_LLM_jud.md>)
6. [Step 5: View and interpret results](<06_Step_5_View_and_interpret_results.md>)
7. [Step 6: Create an improved version](<07_Step_6_Create_an_improved_version.md>)
8. [Step 8: Compare results](<08_Step_8_Compare_results.md>)
9. [Step 9: Continue iterating](<09_Step_9_Continue_iterating.md>)
10. [Additional resources](<10_Additional_resources.md>)
