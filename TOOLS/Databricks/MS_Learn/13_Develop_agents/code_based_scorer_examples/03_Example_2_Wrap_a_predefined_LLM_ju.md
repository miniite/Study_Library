---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/code_based_scorer_examples/03_Example_2_Wrap_a_predefined_LLM_ju"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/code-based-scorer-examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Code-based scorer examples - Example 2: Wrap a predefined LLM judge

[← Example 1: Access data from the `Trace`](<02_Example_1_Access_data_from_the_Tra.md>) · [Example 3: Use `expectations` →](<04_Example_3_Use_expectations.md>) · section 3/11 of [Code-based scorer examples](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Examples of custom code-based scorers for MLflow GenAI evaluation, including trace access, wrapping LLM judges, expectations, multiple feedback objects, and error handling.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/code-based-scorer-examples](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/code-based-scorer-examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a custom scorer that wraps MLflow's [built-in LLM judges](<../scorers.md>). Use this to preprocess trace data for the judge or post-process its feedback.

This example demonstrates how to wrap the [`is_context_relevant`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html?highlight=context_r#mlflow.genai.judges.is_context_relevant) judge to evaluate whether the assistant's response is relevant to the user's query. Specifically, the `inputs` field for `sample_app` is a dictionary like: `{"messages": [{"role": ..., "content": ...}, ...]}`. This scorer extracts the content of the last user message to pass to the relevance judge.

```python
import mlflow
from mlflow.entities import Trace, Feedback
from mlflow.genai.judges import is_context_relevant
from mlflow.genai.scorers import scorer
from typing import Any

@scorer
def is_message_relevant(inputs: dict[str, Any], outputs: str) -> Feedback:
    last_user_message_content = None
    if "messages" in inputs and isinstance(inputs["messages"], list):
        for message in reversed(inputs["messages"]):
            if message.get("role") == "user" and "content" in message:
                last_user_message_content = message["content"]
                break

    if not last_user_message_content:
        raise Exception("Could not extract the last user message from inputs to evaluate relevance.")

    # Call the `relevance_to_query judge. It will return a Feedback object.
    return is_context_relevant(
        request=last_user_message_content,
        context={"response": outputs},
    )

# Evaluate the scorer using the pre-generated traces from the prerequisite code block.
custom_relevance_eval_results = mlflow.genai.evaluate(
    data=generated_traces,
    scorers=[is_message_relevant]
)
```
