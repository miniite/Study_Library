---
id: "TOOLS/Databricks/MS_Learn/11_Genie/conversation_api/09_Best_practices_and_limits"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use the Genie Agents API - Best practices and limits

[← Genie API reference](<08_Genie_API_reference.md>) · [overview ↑](<_index.md>) · section 9/9 of [Use the Genie Agents API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Use the Genie API to integrate Genie Agents into apps and deploy agents across workspaces, with links to the Agent mode and Conversation API references.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Best practices for using the Genie API

To maintain performance and reliability when using the Genie API:

- **Implement retry logic with exponential backoff**: The API doesn't retry failed requests for you, so add your own queuing and exponential backoff. This helps your application handle transient failures and avoid unnecessary repeat requests as it grows.
- **Log API responses**: Implement comprehensive logging of API requests and responses to help with debugging, monitoring usage patterns, and tracking costs.
- **Poll for status updates every 1 to 5 seconds**: Continue polling until a conclusive message status, such as `COMPLETED`, `FAILED`, or `CANCELLED`, is received. Limit polling to 10 minutes for most queries. If there is no conclusive response after 10 minutes, stop polling and return a timeout error or prompt the user to manually check the query status later.
- **Use exponential backoff for polling**: Increase the delay between polls up to a maximum of one minute. This reduces unnecessary requests for long-running queries while still allowing low latency for fast ones.
- **Start a new conversation for each session**: Avoid reusing conversation threads across sessions, as this can reduce accuracy due to unintended context reuse.
- **Maintain conversation limits**: To manage old conversations and stay under the 200,000 conversation limit:
  1. Use the [`GET /api/2.0/genie/spaces/{space_id}/conversations`](https://docs.databricks.com/api/workspace/genie/listconversations) endpoint to see all existing conversation threads in an agent.
  2. Identify conversations that are no longer needed, such as older conversations or test conversations.
  3. Use the [`DELETE /api/2.0/genie/spaces/{space_id}/conversations/{conversation_id}`](https://docs.databricks.com/api/workspace/genie/deleteconversation) endpoint to remove conversations programmatically.

## Monitor the agent

After your application is set up, you can monitor questions and responses in the Databricks UI.

Encourage users to test the agent so that you learn about the types of questions they are likely to ask and the responses they receive. Provide users with [guidance](<../talk_to_genie/_index.md>) to help them start testing the agent. Use the **Monitoring** tab to view questions and responses. See [Monitor the agent](<../monitor/_index.md>).

You can also use audit logs to monitor activity in a Genie Agent. See [Genie Agent events](<../../25_Administration/audit_logs_05dc40/_index.md>).
