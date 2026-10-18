---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/non_conversational_agents/09_Log_user_feedback"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/non-conversational-agents"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Non-conversational AI agents using MLflow - Log user feedback

[← Test the deployed agent](<08_Test_the_deployed_agent.md>) · [Clean up resources →](<10_Clean_up_resources.md>) · section 9/10 of [Non-conversational AI agents using MLflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Build non-conversational agents that process structured inputs and provide specific outputs without maintaining conversation state using Custom Agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/non-conversational-agents](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/non-conversational-agents); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Even for non-conversational agents, collecting user feedback is crucial for continuous improvement. User-facing frontend applications can allow users to accept or reject individual answers provided by the agent. This feedback can then be logged to MLflow using the `trace_id` and `span_id` included in the response.

**Common feedback scenarios for non-conversational agents:**

- **Accuracy feedback**: "Was this yes/no answer correct?"
- **Relevance feedback**: "Was the reasoning appropriate for the question?"
- **Quality feedback**: "Was the supporting evidence sufficient?"
- **Error reporting**: "Did the agent misunderstand the document content?"

The following cell demonstrates how to log feedback for an individual answer using the `span_id` returned in the response.

```python
import mlflow
from mlflow.entities import AssessmentSource
import time

# Wait 1 second to make sure the trace is ready for feedback logging
time.sleep(1)

# Get the response from the previous test (extract span_id from first result)
# In a real application, this would come from the API response
response_dict = response.as_dict()
first_prediction = response_dict["predictions"][0]
first_result = first_prediction["results"][0]

# Assert we have the required IDs for feedback logging
assert (
    first_result.get("span_id") is not None
), "span_id is required for feedback logging"
assert (
    first_prediction.get("trace_id") is not None
), "trace_id is required for feedback logging"

span_id = first_result["span_id"]
trace_id = first_prediction["trace_id"]
question_text = first_result["question_text"]
answer = first_result["answer"]

print(f"Logging feedback for question: '{question_text}'")
print(f"Agent answer: {answer}")
print(f"Span ID: {span_id}")
print(f"Trace ID: {trace_id}")

try:
    # Example: User provides positive feedback on this specific answer
    mlflow.log_feedback(
        trace_id=trace_id,
        span_id=span_id,
        name="user_feedback",
        value=True,  # True for positive, False for negative
        source=AssessmentSource(source_type="HUMAN"),
        rationale="Answer was accurate and well-reasoned",
    )

    print("✅ Feedback logged successfully!")

except Exception as e:
    print(f"Note: Could not log feedback in this environment: {e}")
```
