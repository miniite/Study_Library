---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/align_judges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/align-judges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Align LLM judges with human feedback

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/align-judges)

<!-- explainer:start -->
> **From Microsoft Learn** - Align MLflow LLM judges with human evaluation standards to create domain-specific evaluators.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/align-judges](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/align-judges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Judge alignment teaches LLM judges to match human evaluation standards through systematic feedback. This process transforms generic evaluators into domain-specific experts that understand your unique quality criteria, improving agreement with human assessments by 30 to 50 percent compared to baseline judges.

The same alignment workflow applies to both [built-in judges](<../judges.md>) (such as `RelevanceToQuery`, `Safety`, or `Correctness`) and [custom judges](<../custom_judge.md>) created with `make_judge()`. Use alignment with built-in judges to adapt their generic criteria to your domain, or with custom judges to refine specialized evaluation logic.

Judge alignment follows a three-step workflow:

1. **Generate initial assessments**: Use a built-in or custom judge to evaluate traces and establish a baseline.
2. **Collect human feedback**: Domain experts review and correct judge assessments.
3. **Align and deploy**: Invoke the judge's `align()` method to create a new judge that is more aligned with human feedback.

The system supports the optimizers that are available in the package [`mlflow.genai.judges.optimizers`](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/alignment/#alignment-optimizers).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 1: Set up the judge and generate traces](<02_Step_1_Set_up_the_judge_and_genera.md>)
3. [Step 2: Collect human feedback](<03_Step_2_Collect_human_feedback.md>)
4. [Step 3: Align and register the judge](<04_Step_3_Align_and_register_the_judg.md>)
5. [Validate alignment](<05_Validate_alignment.md>)
6. [Create custom alignment optimizers](<06_Create_custom_alignment_optimizers.md>)
