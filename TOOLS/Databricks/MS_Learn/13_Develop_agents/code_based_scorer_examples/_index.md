---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/code_based_scorer_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/code-based-scorer-examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Code-based scorer examples

**Learn page, split into 11 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/code-based-scorer-examples)

<!-- explainer:start -->
> **From Microsoft Learn** - Examples of custom code-based scorers for MLflow GenAI evaluation, including trace access, wrapping LLM judges, expectations, multiple feedback objects, and error handling.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/code-based-scorer-examples](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/code-based-scorer-examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In MLflow Evaluation for AI, [custom code-based scorers](<../custom_scorers.md>) allow you to define flexible evaluation metrics for your agent or application. This set of examples and the companion [example notebook](#example-notebook) illustrate many patterns for using code-based scorers with different options for inputs, outputs, implementation, and error handling.

The image below illustrates some custom scorers' outputs as metrics in the MLflow UI.

![Custom Scorer Development](<../../_media/custom_scorer_results_e55866_64bfce.png>)

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Example 1: Access data from the `Trace`](<02_Example_1_Access_data_from_the_Tra.md>)
3. [Example 2: Wrap a predefined LLM judge](<03_Example_2_Wrap_a_predefined_LLM_ju.md>)
4. [Example 3: Use `expectations`](<04_Example_3_Use_expectations.md>)
5. [Example 4: Return multiple feedback objects](<05_Example_4_Return_multiple_feedback.md>)
6. [Example 5: Use your own LLM for a judge](<06_Example_5_Use_your_own_LLM_for_a_j.md>)
7. [Example 6: Class-based scorer definition (offline evaluation only)](<07_Example_6_Class_based_scorer_defin.md>)
8. [Example 7: Error handling in scorers](<08_Example_7_Error_handling_in_scorer.md>)
9. [Example 8: Naming conventions in scorers](<09_Example_8_Naming_conventions_in_sc.md>)
10. [Example 9: Chaining evaluation results](<10_Example_9_Chaining_evaluation_resu.md>)
11. [Example 10: Conditional logic with guidelines](<11_Example_10_Conditional_logic_with.md>)
