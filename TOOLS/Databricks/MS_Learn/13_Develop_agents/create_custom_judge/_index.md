---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_custom_judge"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-judge/create-custom-judge"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a custom judge using make_judge()

**Learn page, split into 4 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-judge/create-custom-judge)

<!-- explainer:start -->
> **From Microsoft Learn** - Create custom LLM judges in MLflow with make\_judge() to evaluate GenAI agents, including trace-based judges that analyze execution traces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-judge/create-custom-judge](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-judge/create-custom-judge); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Custom judges are LLM-based scorers in MLflow that evaluate your GenAI agents against specific quality criteria. This tutorial shows you how to create custom judges and use them to evaluate a customer support agent using `make_judge()`. For API details, see the [MLflow documentation](https://mlflow.org/docs/3.4.0/api_reference/python_api/mlflow.genai.html#mlflow.genai.judges.make_judge).

This tutorial takes you through the following steps. For an example notebook containing the code on this page, see [Example notebook](#notebook).

1. Create a sample agent to evaluate.
2. Define three custom judges to evaluate different criteria.
3. Build an evaluation dataset with test cases.
4. Run evaluations and compare results across different agent configurations.

## Sections (read in order)

1. [Step 1: Create an agent to evaluate](<01_Step_1_Create_an_agent_to_evaluate.md>)
2. [Step 2: Define custom judges](<02_Step_2_Define_custom_judges.md>)
3. [Step 3: Create a sample evaluation dataset](<03_Step_3_Create_a_sample_evaluation.md>)
4. [Step 4: Evaluate your agent using the judges](<04_Step_4_Evaluate_your_agent_using_t.md>)
