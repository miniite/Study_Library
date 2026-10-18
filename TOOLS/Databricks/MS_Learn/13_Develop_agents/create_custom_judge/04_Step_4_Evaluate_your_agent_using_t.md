---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_custom_judge/04_Step_4_Evaluate_your_agent_using_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-judge/create-custom-judge"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a custom judge using make_judge() - Step 4: Evaluate your agent using the judges

[← Step 3: Create a sample evaluation dataset](<03_Step_3_Create_a_sample_evaluation.md>) · [overview ↑](<_index.md>) · section 4/4 of [Create a custom judge using make_judge()](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Create custom LLM judges in MLflow with make\_judge() to evaluate GenAI agents, including trace-based judges that analyze execution traces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-judge/create-custom-judge](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-judge/create-custom-judge); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use multiple judges together to evaluate different aspects of your agent. Run evaluations to compare behavior when the agent attempts to resolve issues versus when it doesn't.

```python
# Evaluate with all three judges when the agent does NOT try to resolve issues
RESOLVE_ISSUES = False

result_unresolved = mlflow.genai.evaluate(
    data=eval_dataset,
    predict_fn=customer_support_agent,
    scorers=[
        issue_resolution_judge,      # Checks inputs/outputs
        expected_behaviors_judge,    # Checks expected behaviors
        tool_call_judge,             # Validates tool usage
    ],
)

# Evaluate when the agent DOES try to resolve issues
RESOLVE_ISSUES = True

result_resolved = mlflow.genai.evaluate(
    data=eval_dataset,
    predict_fn=customer_support_agent,
    scorers=[
        issue_resolution_judge,
        expected_behaviors_judge,
        tool_call_judge,
    ],
)
```

The evaluation results show how each judge rates the agent:

- **issue\_resolution**: Rates conversations as 'fully\_resolved', 'partially\_resolved', or 'needs\_follow\_up'
- **expected\_behaviors**: Checks if responses exhibit expected behaviors ('meets\_expectations', 'partially\_meets', 'does\_not\_meet')
- **tool\_call\_correctness**: Validates whether appropriate tools were called (true/false)

## Example notebook

#### Create custom judge notebook

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow3/create-custom-judge.html)

## Additional resources

- [Evaluate and improve an agent](<../evaluate_app/_index.md>) - Use custom judges in end-to-end evaluation workflows
- [Production monitoring for GenAI](<../production_monitoring/_index.md>) - Deploy custom judges for continuous quality monitoring in production
- [Align judges with human feedback](<../align_judges/_index.md>) - The base judge is a starting point. As you gather expert feedback on your application's outputs, align the LLM judges to the feedback to further improve judge accuracy.
