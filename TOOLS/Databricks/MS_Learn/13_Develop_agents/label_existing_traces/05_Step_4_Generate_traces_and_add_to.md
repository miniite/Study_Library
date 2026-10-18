---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/label_existing_traces/05_Step_4_Generate_traces_and_add_to"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable experts and collaborators to label traces - Step 4: Generate traces and add to the labeling session

[← Step 2: Define labeling schemas](<04_Step_2_Define_labeling_schemas.md>) · [Step 5: Share the Review App with experts →](<06_Step_5_Share_the_Review_App_with_e.md>) · section 5/8 of [Enable experts and collaborators to label traces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Use the MLflow Review App to have domain experts review and label existing agent traces, collecting structured feedback and ground-truth expectations for evaluation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After your labeling session is created, you must add traces to it. Traces are copied into the labeling session, so any labels or modifications made during the review process don't affect your original logged traces.

You can add any trace in your MLflow Experiment. See [Create and manage labeling sessions](<../labeling_sessions/_index.md>) for more details.

Note

After the traces are generated, you can also add them to the labeling session by selecting the traces in the Trace tab, clicking **Export Traces**, and then selecting the labeling session you created earlier.

```python
import mlflow

# Use version tracking to be able to easily query for the traces
tracked_model = mlflow.set_active_model(name="my_app")

# Run the app to generate traces
sample_messages_1 = [
    {"role": "user", "content": "what issues does john doe have?"},
]
summary1_output = my_app(sample_messages_1)

sample_messages_2 = [
    {"role": "user", "content": "what issues does acme corp have?"},
]
summary2_output = my_app(sample_messages_2)

# Query for the traces we just generated
traces = mlflow.search_traces(model_id=tracked_model.model_id)

# Add the traces to the session
label_summaries.add_traces(traces)

# Print the URL to share with your domain experts
print(f"Share this Review App with your team: {label_summaries.url}")
```
