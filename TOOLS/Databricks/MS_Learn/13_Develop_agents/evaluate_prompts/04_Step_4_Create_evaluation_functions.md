---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_prompts/04_Step_4_Create_evaluation_functions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/evaluate-prompts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate and compare prompt versions - Step 4: Create evaluation functions and custom metrics

[← Step 3: Create evaluation dataset](<03_Step_3_Create_evaluation_dataset.md>) · [Step 5: Run comparative evaluation →](<05_Step_5_Run_comparative_evaluation.md>) · section 4/6 of [Evaluate and compare prompt versions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to evaluate different prompt versions to identify the most effective ones for your agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/evaluate-prompts](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/evaluate-prompts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Define functions that use your prompt versions and create custom evaluation metrics:

```python
def create_summary_function(prompt_name: str, version: int):
    """Create a summarization function for a specific prompt version."""

    @mlflow.trace
    def summarize_content(content: str) -> dict:
        # Load the prompt version
        prompt = mlflow.genai.load_prompt(
            name_or_uri=f"prompts:/{prompt_name}/{version}"
        )

        # Format and call the LLM
        formatted_prompt = prompt.format(content=content)

        response = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[{"role": "user", "content": formatted_prompt}],
            temperature=0.1
        )

        return {"summary": response.choices[0].message.content}

    return summarize_content
```

### Create a judge with a custom prompt

Create a [judge](<../scorers.md>) with a custom prompt to evaluate specific criteria using [`make_judge`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.make_judge):

```python
from mlflow.genai import make_judge

# Create a custom judge using make_judge
sentence_count_judge = make_judge(
    name="sentence_count_compliance",
    instructions="""Evaluate if this summary follows the 2-sentence requirement.

Summary: {{ outputs }}

Count the sentences carefully. Return true if the summary has exactly 2 sentences, and false otherwise.""",
    feedback_value_type=bool,
)
```

Databricks recommends `feedback_value_type=bool` for pass/fail judges. MLflow aggregates boolean feedback into an average, so you get a pass rate to compare versions on and a better experience in the MLflow UI.
