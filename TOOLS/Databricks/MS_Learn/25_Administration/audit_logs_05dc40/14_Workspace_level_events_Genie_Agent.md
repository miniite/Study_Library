---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/14_Workspace_level_events_Genie_Agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Genie Agent events

[← Workspace-level events - Chat events in Genie One](<13_Workspace_level_events_Chat_events.md>) · [Workspace-level events - Instance pool events →](<15_Workspace_level_events_Instance_po.md>) · section 14/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [Genie Agents](<../../11_Genie/genie_agents.md>).

These events are logged under the `service_name` of `aibiGenie`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createSpace` | A user creates a new Genie Agent. The `space_id` of the new space is logged in the `response` column. |  |
| `createFile` | A user uploads a new file to a Genie conversation | - `space_id` - `conversation_id` |
| `deleteFile` | A user deletes a file from a Genie conversation | - `space_id` - `instruction_id` |
| `getSpace` | A user accesses the Genie Agent. | - `space_id` |
| `listSpaces` | A user lists all available Genie Agents. |  |
| `updateSpace` | A user updates the settings of a Genie Agent. This can include the title, description, warehouse, tables, sample questions, and the **Run as** setting, which determines if a shared space embeds the publisher's credentials or authenticates with the viewer's credentials. | - `space_id` - `display_name` - `description` - `warehouse_id` - `table_identifiers` - `run_as_type` |
| `trashSpace` | A Genie Agent is moved to trash. | - `space_id` |
| `cloneSpace` | A user clones a Genie Agent. | - `space_id` |
| `addDataSources` | A user adds data sources to a Genie Agent. | - `space_id` |
| `removeDataSources` | A user removes data sources from a Genie Agent. | - `space_id` |
| `updateGenieColumnConfigs` | A user updates column configurations for a Genie Agent, including visibility, indexing, and sampling settings. | - `space_id` - `column_configs` |
| `genieGetSpace` | A user accesses details about a Genie Agent using the API. | - `space_id` |
| `createGenieAgent` | A user creates a Genie Agent using the Genie Agents API. The resource name of the new agent, in the format `agents/{id}`, is logged in the `response` column. |  |
| `getGenieAgent` | A user accesses a Genie Agent using the Genie Agents API. | - `name` |
| `updateGenieAgent` | A user updates a Genie Agent using the Genie Agents API. The `genie_agent` parameter contains only the agent's resource name. The updated settings aren't logged. | - `genie_agent` |
| `deleteGenieAgent` | A user deletes a Genie Agent using the Genie Agents API. | - `name` |
| `listGenieAgents` | A user lists Genie Agents using the Genie Agents API. |  |
| `createConversation` | A user creates a new conversation thread in the Genie Agent. | - `space_id` |
| `listConversations` | A user opens the list of conversations in the Genie Agent. | - `space_id` |
| `genieStartConversationMessage` | A user starts a conversation thread with a message using the API. | - `space_id` - `conversation_id` |
| `getConversation` | A user opens a conversation thread in the Genie Agent. | - `conversation_id` - `space_id` |
| `updateConversation` | A user updates a conversation thread's title. | - `conversation_id` - `space_id` |
| `deleteConversation` | A user deletes a conversation thread in the Genie Agent. | - `conversation_id` - `space_id` |
| `listConversationShares` | A user accesses the list of shares for a conversation. | - `conversation_id` - `space_id` |
| `getConversationShare` | A user accesses the details of a conversation share. | - `conversation_id` - `share_id` - `space_id` |
| `updateConversationShare` | A user updates the sharing settings of a conversation. | - `conversation_id` - `share_id` - `space_id` |
| `createConversationMessage` | A user submits a new message to the Genie Agent in Chat mode. | - `conversation_id` - `space_id` |
| `genieCreateConversationMessage` | A user submits a new message to the Genie Agent in Chat mode using the API. | - `conversation_id` - `space_id` - `message_id` |
| `createAgenticResponse` | A user submits a new message to the Genie Agent in Agent mode. | - `conversation_id` - `space_id` |
| `genieCreateAgenticResponse` | A user submits a new message to the Genie Agent in Agent mode using the API. | - `conversation_id` - `space_id` |
| `getConversationMessage` | A user accesses a message in the Genie Agent. | - `conversation_id` - `space_id` - `message_id` |
| `genieGetConversationMessage` | A user retrieves a specific message in a conversation using the API. | - `conversation_id` - `space_id` - `message_id` |
| `deleteConversationMessage` | A user deletes an existing message. | - `conversation_id` - `space_id` - `message_id` |
| `regenerateConversationMessage` | A user regenerates a message response. | - `conversation_id` - `message_id` - `space_id` |
| `updateConversationMessage` | A user updates an existing message. | - `conversation_id` - `message_id` - `space_id` |
| `updateConversationMessageFeedback` | A user submits a [feedback rating](<../../11_Genie/monitor/02_Review_responses.md#response-feedback>) on a message. | - `conversation_id` - `feedback_rating` - `message_id` - `space_id` |
| `createConversationMessageAttachment` | A user creates an attachment on a message. | - `conversation_id` - `message_id` - `space_id` |
| `updateMessageAttachment` | A user updates an attachment on a message. | - `conversation_id` - `space_id` - `message_id` - `attachment_id` |
| `cancelMessage` | A user cancels a running message in a Genie Agent. | - `conversation_id` - `message_id` - `space_id` |
| `listGenieSpaceMessages` | A user accesses the list of messages in a Genie Agent. | - `space_id` |
| `listGenieSpaceUserMessages` | A user accesses the list of their own messages in a Genie Agent. | - `space_id` |
| `getConversationFileUploadJob` | A user checks the status of a file upload job in a conversation. | - `space_id` - `conversation_id` - `job_id` |
| `genieGetMessageQueryResult` | Genie retrieves the query results associated with a message using the API. | - `conversation_id` - `space_id`, `message_id` |
| `genieGetMessageAttachmentQueryResult` | A user retrieves the query results for message attachments using the API. | - `conversation_id` - `space_id` - `attachment_id` |
| `executeFullQueryResult` | A user retrieves the full query results using the API (up to ~1GB in size). | - `space_id` - `conversation_id` - `message_id` |
| `genieExecuteMessageQuery` | Genie executes generated SQL to return query results, including refresh data actions using the API. | - `conversation_id` - `space_id` - `message_id` |
| `genieExecuteMessageAttachmentQuery` | Genie executes a query for message attachment results using the API. | - `conversation_id` - `space_id` - `message_id` - `attachment_id` |
| `getMessageQueryResult` | Genie retrieves the query results associated with a message. | - `conversation_id` - `space_id`, `message_id` |
| `executeQuery` | A user executes a query in a Genie Agent. | - `space_id` |
| `getQueryResult` | A user retrieves query results from a Genie Agent. | - `space_id` |
| `executeMessageQuery` | A user executes a query associated with a message. | - `conversation_id` - `space_id` - `message_id` |
| `executeMessageAttachmentQuery` | A user executes a query for a message attachment. | - `conversation_id` - `space_id` - `message_id` - `attachment_id` |
| `getMessageAttachmentQueryResult` | A user retrieves query results for a message attachment. | - `conversation_id` - `space_id` - `message_id` - `attachment_id` |
| `summarizeSqlExecutionResults` | Genie summarizes the results of a SQL query execution. | - `conversation_id` - `message_id` - `space_id` |
| `cancelStatement` | A user cancels a running SQL statement in a Genie Agent. | - `space_id` |
| `createInstruction` | A user creates an instruction for a Genie Agent. | - `space_id` - `instruction_type` |
| `listInstructions` | A user navigates to the Instructions tab or the Data tab. | - `space_id` - `conversation_id` (Only used when listing fileinstructions in a conversation.) |
| `updateInstruction` | A user updates an instruction for a Genie Agent. | - `space_id` - `instruction_id` |
| `deleteInstruction` | A user deletes an instruction for a Genie Agent. | - `space_id` - `instruction_id` |
| `updateSampleQuestions` | A user updates the default sample questions for the space. | - `space_id` |
| `createCuratedQuestion` | A user creates a sample question or benchmark question. | - `space_id` |
| `deleteCuratedQuestion` | A user deletes a sample question or benchmark question. | - `space_id` - `curated_question_id` |
| `listCuratedQuestions` | A user accesses the list of sample questions or benchmark questions in a space. This is logged whenever users open a new chat, view benchmarks, or add sample questions. | - `space_id` |
| `updateCuratedQuestion` | A user updates a sample question or benchmark question. | - `space_id` - `curated_question_id` |
| `createEvaluationResult` | Genie creates an evaluation result for a specific question in a benchmark run. | - `space_id` - `eval_id` |
| `getEvaluationResult` | A user accesses the results for a specific question in a benchmark run. | - `space_id` - `eval_id` |
| `getEvaluationResultDetails` | A user accesses the query results for a specific question in a benchmark run. | - `space_id` - `eval_id` |
| `updateEvaluationResult` | A user updates their evaluation result for a specific question. | - `space_id` - `eval_id` |
| `createEvaluationRun` | A user creates a new benchmark run. | - `space_id` |
| `listEvaluationResults` | A user accesses the list of results for an benchmark run. | - `space_id` - `run_id` |
| `listEvaluationRuns` | A user accesses the list of all benchmark runs. | - `space_id` |
| `getEvaluationRun` | A user accesses the details of a specific benchmark run. | - `run_id` - `space_id` |
| `cancelEvaluationRun` | A user cancels a running benchmark run. | - `space_id` - `run_id` |
| `resumeEvaluationRun` | A user resumes a previously canceled benchmark run. | - `space_id` - `run_id` |
| `deleteEvaluationRun` | A user deletes an benchmark run. | - `space_id` - `run_id` |
| `startBenchmarkSuggestions` | A user starts generating benchmark suggestions for a Genie Agent. | - `space_id` |
| `getBenchmarkDebug` | A user accesses debug information for a specific benchmark result. | - `space_id` - `run_id` - `result_id` |
| `createConversationMessageComment` | A user adds a feedback comment to a message. Request review actions are also saved through this event. For example queries, see [Return requests for review](<../../11_Genie/audit.md#review-request>). | - `conversation_id` - `space_id` - `message_id` |
| `listConversationMessageComments` | A user accesses a list of the feedback comments from a space. | - `space_id` - `conversation_ids` - `message_ids` - `user_ids` - `comment_types` |
| `deleteConversationMessageComment` | A user deletes a feedback comment added to a message. | - `conversation_id` - `space_id` - `message_id` - `message_comment_id` |
