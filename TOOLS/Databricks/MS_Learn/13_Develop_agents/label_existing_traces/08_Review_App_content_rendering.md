---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/label_existing_traces/08_Review_App_content_rendering"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable experts and collaborators to label traces - Review App content rendering

[← Step 6: View and use collected labels](<07_Step_6_View_and_use_collected_labe.md>) · [overview ↑](<_index.md>) · section 8/8 of [Enable experts and collaborators to label traces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Use the MLflow Review App to have domain experts review and label existing agent traces, collecting structured feedback and ground-truth expectations for evaluation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When labeling existing traces, the Review App uses the inputs and outputs from existing traces and stores results in MLflow Traces inside a [labeling session](<../labeling_sessions/_index.md>). You must provide a custom [labeling schema](<../labeling_schemas/_index.md>) to define the questions and criteria for your use case.

The Review App automatically renders different content types from your MLflow Trace:

- **Retrieved documents**: Documents within a [`RETRIEVER` span](<../overview.md>) are rendered for display
- **OpenAI format messages**: Inputs and outputs of the MLflow Trace following OpenAI chat conversations are rendered:
  - `outputs` that contain an OpenAI format [ChatCompletions](https://platform.openai.com/docs/api-reference/chat/object) object
  - `inputs` or `outputs` dicts that contain a `messages` key with an [array of OpenAI format chat messages](https://platform.openai.com/docs/api-reference/chat/create#chat-create-messages)
    - If the `messages` array contains OpenAI format tool calls, tool calls are also rendered
- **Dictionaries**: Inputs and outputs of the MLflow Trace that are dicts are rendered as pretty-printed JSONs

Otherwise, the content of the `input` and `output` from the root span of each trace are used as the primary content for review.

## Example notebook

The following notebook includes all of the code on this page.

#### Collect domain expert feedback notebook

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow3/collect-domain-expert-feedback.html)

## Next steps

### Converting to evaluation datasets

Labels of "expectation" type (such as `expected_summary` from our example) are particularly useful for creating [Evaluation Datasets](<../build_eval_dataset/_index.md>). These datasets can then be used with [`mlflow.genai.evaluate()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.evaluate) to systematically test new versions of your agent against expert-defined ground truth.

**Next step:** [Building MLflow evaluation datasets](<../build_eval_dataset/_index.md>)
