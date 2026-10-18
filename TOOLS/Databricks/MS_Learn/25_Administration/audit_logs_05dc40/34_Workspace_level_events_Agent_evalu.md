---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/34_Workspace_level_events_Agent_evalu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Agent evaluation events

[← Workspace-level events - Workspace files events](<33_Workspace_level_events_Workspace_f.md>) · [Workspace-level events - Knowledge Assistant events →](<35_Workspace_level_events_Knowledge_A.md>) · section 34/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 34/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to agent evaluation, including [production monitoring](<../../13_Develop_agents/production_monitoring/_index.md>), [evaluation datasets](<../../13_Develop_agents/eval_datasets/_index.md>), [human evaluation](<../../13_Develop_agents/human_feedback.md>), and [synthetic evaluation data generation](<../../13_Develop_agents/synthesize_evaluation_set/_index.md>).

#### Production monitoring events

These events are related to [production monitoring](<../../13_Develop_agents/production_monitoring/_index.md>), including [scorers](<../../13_Develop_agents/scorers.md>), metric backfill, and trace archival.

These events are logged under the `service_name` of `agentEvaluation`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `getChatAssessments` | A user requests [LLM-judge assessments](<../../13_Develop_agents/scorers.md>) on an agent response. | - `experiment_id` - `requested_assessments` |
| `getChatCompletions` | A user requests an LLM to evaluate an agent response. For example, by invoking a judge created by [make\_judge](<../../13_Develop_agents/create_custom_judge/_index.md>). | none |
| `createScheduledScorers` | A user creates scorers for an experiment. | - `experiment_id` - `scheduled_scorers.scorers.name` - `scheduled_scorers.scorers.sample_rate` |
| `getScheduledScorers` | A user retrieves scorers for an experiment. | - `experiment_id` |
| `updateScheduledScorers` | A user updates scorers for an experiment. | - `experiment_id` - `scheduled_scorers.scorers.name` - `scheduled_scorers.scorers.sample_rate` |
| `deleteScheduledScorers` | A user deletes scorers for an experiment. | - `experiment_id` |
| `runMetricBackfill` | A user runs a metric backfill for an experiment. | - `experiment_id` - `start_timestamp_ms` - `end_timestamp_ms` |
| `startTraceArchival` | A user starts trace archival for an experiment. | - `experiment_id` - `archive_table_fullname` |
| `stopTraceArchival` | A user stops trace archival for an experiment. | - `experiment_id` |

#### Evaluation dataset events

These events are related to [evaluation datasets](<../../13_Develop_agents/eval_datasets/_index.md>), including CRUD operations for datasets and dataset records, batch operations, and expectations management.

These events are logged under the `service_name` of `agentEvaluation`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createDataset` | A user creates an evaluation dataset. | - `dataset.dataset_id` - `dataset.name` |
| `getDataset` | A user retrieves an evaluation dataset. | - `dataset_id` |
| `listDatasets` | A user lists evaluation datasets. | - `filter` - `order_by` |
| `updateDataset` | A user updates an evaluation dataset. | - `dataset_id` - `dataset.dataset_id` - `dataset.name` |
| `deleteDataset` | A user deletes an evaluation dataset. | - `dataset_id` |
| `createDatasetRecord` | A user creates a record in an evaluation dataset. | - `dataset_id` - `dataset_record.dataset_record_id` |
| `getDatasetRecord` | A user retrieves a record from an evaluation dataset. | - `dataset_id` - `dataset_record_id` |
| `listDatasetRecords` | A user lists records in an evaluation dataset. | - `dataset_id` |
| `updateDatasetRecord` | A user updates a record in an evaluation dataset. | - `dataset_id` - `dataset_record_id` - `dataset_record.dataset_record_id` |
| `deleteDatasetRecord` | A user deletes a record from an evaluation dataset. | - `dataset_id` - `dataset_record_id` |
| `batchCreateDatasetRecords` | A user creates multiple records in an evaluation dataset in a single batch operation. | - `dataset_id` - `requests.dataset_id` - `requests.dataset_record.dataset_record_id` |
| `upsertExpectations` | A user upserts expectations for a record in an evaluation dataset. | - `dataset_id` - `dataset_record_id` |

#### Synthetic data generation events

These events are related to [synthetic evaluation data generation](<../../13_Develop_agents/synthesize_evaluation_set/_index.md>).

These events are logged under the `service_name` of `agentEvaluation`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `generateQuestions` | A user generates synthetic questions for evaluation. | - `experiment_id` - `instance_id` - `num_questions` |
| `generateAnswer` | A user generates synthetic answers for evaluation. | - `answer_types` - `experiment_id` - `instance_id` |

#### Review app events

These events are related to [review apps for human evaluation](<../../13_Develop_agents/human_feedback.md>), including review app management, labeling sessions, and item management.

These events are logged under the `service_name` of `agentEvaluation`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createReviewApp` | A user creates a review app for human evaluation. | - `review_app.experiment_id` - `review_app.review_app_id` |
| `getReviewApp` | A user retrieves a review app. | - `review_app_id` |
| `listReviewApps` | A user lists review apps. | none |
| `updateReviewApp` | A user updates a review app. | - `review_app.experiment_id` - `review_app.review_app_id` - `review_app_id` |
| `createLabelingSession` | A user creates a labeling session in a review app. | - `labeling_session.labeling_session_id` - `labeling_session.mlflow_run_id` - `labeling_session.name` - `review_app_id` |
| `getLabelingSession` | A user retrieves a labeling session from a review app. | - `labeling_session_id` - `review_app_id` |
| `listLabelingSessions` | A user lists labeling sessions in a review app. | - `review_app_id` |
| `updateLabelingSession` | A user updates a labeling session in a review app. | - `labeling_session.labeling_session_id` - `labeling_session.mlflow_run_id` - `labeling_session.name` - `labeling_session_id` - `review_app_id` |
| `deleteLabelingSession` | A user deletes a labeling session from a review app. | - `review_app_id` - `labeling_session_id` |
| `batchCreateItems` | A user creates multiple items in a labeling session in a single batch operation. | - `items.item_id` - `labeling_session_id` - `review_app_id` |
| `getItem` | A user retrieves an item from a labeling session. | - `review_app_id` - `labeling_session_id` - `item_id` |
| `listItems` | A user lists items in a labeling session. | - `labeling_session_id` - `review_app_id` |
| `updateItem` | A user updates an item in a labeling session. | - `review_app_id` - `labeling_session_id` - `item_id` - `item.item_id` |
| `batchDeleteItems` | A user deletes multiple items from a labeling session in a single batch operation. | - `review_app_id` - `labeling_session_id` - `item_ids` |
