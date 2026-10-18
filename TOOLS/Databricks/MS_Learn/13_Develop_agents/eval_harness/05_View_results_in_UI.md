---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/eval_harness/05_View_results_in_UI"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate your agent - View results in UI

[← Answer sheet evaluation](<04_Answer_sheet_evaluation.md>) · [Parameters for `mlflow.genai.evaluate()` →](<06_Parameters_for_mlflow_genai_evalua.md>) · section 5/6 of [Evaluate your agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Use mlflow\.genai.evaluate() to test agent quality against datasets and scorers, comparing app versions and catching regressions before release.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An evaluation run is like a test report that captures everything about how your app performed on a specific dataset. The evaluation run contains a trace for each row in your evaluation dataset annotated with [feedback](<../dev_annotations/_index.md>) from each judge.

Using the evaluation run, you can view aggregate metrics and investigate test cases where your app performed poorly.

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
