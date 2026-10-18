---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/13_Workspace_level_events_Chat_events"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Chat events in Genie One

[← Workspace-level events - Serverless compute events](<12_Workspace_level_events_Serverless.md>) · [Workspace-level events - Genie Agent events →](<14_Workspace_level_events_Genie_Agent.md>) · section 13/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service covers chat conversation tooling in Genie One and internal RPCs. It is separate from the [`aibiGenie`](#ai-bi) service, which covers Genie Agents.

These events are logged under the `service_name` of `genieChat`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `cancelGenieChatConversation` | A user cancels an in-progress chat conversation in Genie One. | - `conversation_id` |
| `createGenieChatResponse` | A user sends a message to a chat conversation in Genie One, generating a response. | - `conversation_id` - `source` - `scope` - `source_entity_name` |
| `createScheduledTask` | A user creates a scheduled chat task in Genie One. | - `parent_asset_name` |
| `deleteGenieChatConversation` | A user deletes a chat conversation in Genie One. | - `conversation_id` |
| `deleteGenieChatWorkspaceData` | An administrator deletes all chat data in Genie One associated with a workspace. |  |
| `deleteScheduledTask` | A user deletes a scheduled chat task in Genie One. | - `insight_id` - `name` |
| `getGenieChatConversation` | A user retrieves a chat conversation in Genie One. | - `conversation_id` |
| `getGenieChatConversationQueryResult` | A user retrieves the query result for an item in a chat conversation in Genie One. | - `conversation_id` - `item_id` |
| `getGenieChatConversationShare` | A user retrieves the sharing settings of a chat conversation in Genie One. | - `conversation_id` |
| `getGenieChatConversationTurnQueryResult` | A user retrieves the query result for an item in a chat conversation in Genie One. | - `conversation_id` - `turn_id` - `item_id` |
| `getGenieChatUserSkillInfo` | A user retrieves information about a skill in Genie One. | - `skill_id` |
| `getScheduledTask` | A user retrieves a scheduled chat task in Genie One. | - `insight_id` - `name` |
| `listGenieChatConversations` | A user lists chat conversations in Genie One. | - `agent_type` - `agent_id` |
| `listGenieChatUserSkills` | A user lists the available skills in Genie One. |  |
| `mcpProxy` | A user invokes a tool on an MCP (Model Context Protocol) server through Azure Databricks. |  |
| `mcpToolInvocation` | The Genie One agent invokes an MCP tool. One event is logged per tool call. |  |
| `readGenieChatUserSkillFile` | A user reads a file belonging to a skill in Genie One. | - `skill_id` - `path` |
| `steerGenieChatConversation` | A user steers a chat conversation in Genie One. | - `conversation_id` |
| `updateGenieChatConnectionToolApprovals` | The approval setting for one or more tools provided by an MCP server is updated. | - `name` - `tools` |
| `updateGenieChatConversationFeedback` | A user submits feedback on a chat conversation in Genie One. | - `conversation_id` |
| `updateGenieChatConversationShare` | A user updates the sharing settings of a chat conversation in Genie One. | - `conversation_id` - `share.acl.allow_account` |
| `updateScheduledTask` | A user updates a scheduled chat task in Genie One. | - `insight_id` - `scheduled_insight.name` |
| `writeGenieChatUserSkillFile` | A user writes a file to a skill in Genie One. | - `skill_name` - `path` - `overwrite` |

For the `updateGenieChatConnectionToolApprovals` event, `name` identifies the MCP server and the scope of the change:

- `connections/{name}` indicates a change to the user-level default.
- `connections/{name}/scopes/{scope_type}:{scope_id}` indicates a change limited to a specific scope. `scope_type` is `scheduled_task` or `conversation`, and `scope_id` is the corresponding scheduled task or conversation ID.

`tools` is a JSON-encoded array. Each entry contains `name`, the MCP tool name, and `approval`, the selected approval setting. Approval settings are:

- `ask`: Always ask the user before calling the tool.
- `auto_approve`: Automatically approve safe tool calls and deny other calls.
- `always_allow`: Always allow the tool to run.
- `deny`: Never allow the tool to run.

A scoped update can also contain `none`, which clears the scoped override so the tool inherits its user-level setting.
