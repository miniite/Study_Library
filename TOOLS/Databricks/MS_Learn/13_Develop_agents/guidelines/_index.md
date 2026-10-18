---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/guidelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a guidelines LLM judge

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines)

<!-- explainer:start -->
> **From Microsoft Learn** - Guidelines judges in MLflow evaluate GenAI outputs against pass/fail natural-language criteria for compliance, tone, and accuracy, with no evaluation code required.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Guidelines LLM judges use pass/fail natural language criteria to evaluate GenAI outputs. They excel at evaluating:

- **Compliance**: "Must not include pricing information"
- **Style/tone**: "Maintain professional, empathetic tone"
- **Requirements**: "Must include specific disclaimers"
- **Accuracy**: "Use only facts from provided context"

For detailed documentation and additional examples, see the [MLflow Guidelines judges documentation](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/guidelines/).

Guidelines LLM judges provide the following benefits:

- **Business-friendly**: Domain experts write criteria without coding
- **Flexible**: Update criteria without code changes
- **Interpretable**: Clear pass/fail conditions
- **Fast iteration**: Rapidly test new criteria

## Sections (read in order)

1. [Ways to use guidelines judges](<01_Ways_to_use_guidelines_judges.md>)
2. [How guidelines work](<02_How_guidelines_work.md>)
3. [`Guidelines()` judge: global guidelines](<03_Guidelines_judge_global_guidelines.md>)
4. [`ExpectationsGuidelines()` judge: per-row guidelines](<04_ExpectationsGuidelines_judge_per_r.md>)
5. [Best practices for writing effective guidelines](<05_Best_practices_for_writing_effecti.md>)
6. [Real world examples](<06_Real_world_examples.md>)
7. [Information about the models powering LLM judges](<07_Information_about_the_models_power.md>)
