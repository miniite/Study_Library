---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_app/06_Step_5_View_and_interpret_results"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Evaluate and improve an agent - Step 5: View and interpret results

[← Step 4: Run evaluation with LLM judges](<05_Step_4_Run_evaluation_with_LLM_jud.md>) · [Step 6: Create an improved version →](<07_Step_6_Create_an_improved_version.md>) · section 6/10 of [Tutorial: Evaluate and improve an agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Evaluate and improve an agent in MLflow using evaluation datasets and LLM judges to assess quality, detect regressions, and compare app versions with `mlflow.genai.evaluate()`.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Running [`mlflow.genai.evaluate()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.evaluate) creates traces with scorer feedback. Each trace corresponds to one row in your evaluation dataset and is annotated with [feedback](<../dev_annotations/_index.md>) from each judge.

Using the evaluation run, you can view aggregate metrics and investigate test cases where your app performed poorly.

This evaluation shows several issues:

- **Poor instruction following** - The agent frequently provides responses that don't match user requests, such as sending detailed product information when asked for simple check-ins, or providing support ticket updates when asked for enthusiastic thank-you messages.
- **Lack of conciseness** - Most emails are unnecessarily long and include excessive details that dilute the key message, failing to communicate efficiently despite instructions to keep emails "concise and personalized".
- **Missing concrete next steps** - The majority of emails fail to end with specific, actionable next steps that include concrete timelines, which was identified as a required element.

### UI

### Assessment summary

1. Click **Experiments** in the sidebar to display the Experiments page.
2. Click on the name of your experiment to open it.
3. In the left sidebar, click **Evaluation runs**. The right pane shows a table of traces.

   ![Evaluation runs table](<../../_media/eval_runs_table_7cd99c_38e3a4.png>)

   If you do not see the Assessments with their **Pass** and **Fail** labels, scroll to the right or hover over the pane separator and click the left-pointing arrow.

   
4. To see the rationale for the **Pass** or **Fail** label, hover over the label.

   ![Hover over label to show rationale](<../../_media/rationale_d04d18_1a5126.gif>)

### Details and add feedback

To see more details for each trace:

1. Click on the request identifier in the **Request** column. A window appears showing the full trace, including inputs and outputs for each step.

   ![Request details window](<../../_media/request_details_70eb16_468232.png>)
2. At the right, you can add Feedback or Expectations to apply to the response for this request. If you do not see the Assessments pane, click ![Assessments button](<../../_media/assessments_button_61e4f9_0cd170.png>). To add a new Assessment, scroll down and click ![Add new assessment button](<../../_media/add_new_assessment_button_e27b59_d1194b.png>).
3. You can use the arrows at either side of this window to step through the requests.

   ![Step through requests using arrows](<../../_media/step_through_requests_91d74b_8c009c.png>)

### SDK

To view detailed results programmatically:

```python
eval_traces = mlflow.search_traces(run_id=eval_results.run_id)

# eval_traces is a Pandas DataFrame that has the evaluated traces.  The column `assessments` includes each judge's feedback.
print(eval_traces)
```
