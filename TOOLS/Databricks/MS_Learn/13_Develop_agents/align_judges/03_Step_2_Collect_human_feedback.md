---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/align_judges/03_Step_2_Collect_human_feedback"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/align-judges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Align LLM judges with human feedback - Step 2: Collect human feedback

[← Step 1: Set up the judge and generate traces](<02_Step_1_Set_up_the_judge_and_genera.md>) · [Step 3: Align and register the judge →](<04_Step_3_Align_and_register_the_judg.md>) · section 3/6 of [Align LLM judges with human feedback](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Align MLflow LLM judges with human evaluation standards to create domain-specific evaluators.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/align-judges](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/align-judges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Collect human feedback to teach the judge your quality standards. Choose from the following approaches:

### Databricks UI review

Collect human feedback when:

- You need domain experts to review outputs.
- You want to iteratively refine feedback criteria.
- You're working with a smaller dataset (< 100 examples).

Use the MLflow UI to manually review and provide feedback:

1. Navigate to your MLflow experiment in the Databricks workspace.
2. Click on the **Traces** tab to see traces.
3. Review each trace and its judge assessment.
4. Add human feedback using the UI's feedback interface.
5. Ensure the feedback name matches your judge's `name` attribute exactly (for example, `relevance_to_query` for a built-in `RelevanceToQuery` instance or `product_quality` for the custom judge above).

### Programmatic feedback

Use programmatic feedback when:

- You have pre-existing ground truth labels.
- You're working with large datasets (100+ examples).
- You need reproducible feedback collection.

If you have existing ground truth labels, log them programmatically:

```python
from mlflow.entities import AssessmentSource, AssessmentSourceType

# Your ground truth data
ground_truth_data = [
    {"trace_id": "<trace_id_1>", "label": "excellent", "rationale": "Comprehensive and accurate description"},
    {"trace_id": "<trace_id_2>", "label": "poor", "rationale": "Missing key product features"},
    {"trace_id": "<trace_id_3>", "label": "good", "rationale": "Accurate but could be more detailed"},
    # ... more ground truth labels
]

# Log human feedback for each trace
for item in ground_truth_data:
    mlflow.log_feedback(
        trace_id=item["trace_id"],
        name=initial_judge.name,  # Must match judge name (built-in or custom)
        value=item["label"],
        rationale=item.get("rationale", ""),
        source=AssessmentSource(
            source_type=AssessmentSourceType.HUMAN,
            source_id="ground_truth_dataset"
        ),
    )
```

### Best practices for feedback collection

- **Diverse reviewers**: Include multiple domain experts to capture varied perspectives
- **Balanced examples**: Include at least 30% negative examples (poor/fair ratings)
- **Clear rationales**: Provide detailed explanations for ratings
- **Representative samples**: Cover edge cases and common scenarios
