---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/custom_llm/06_Manage_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Custom LLM to create an AI agent for text (legacy) - Manage permissions

[← (Optional) Optimize your agent](<05_Optional_Optimize_your_agent.md>) · [Use PDFs in Custom LLM →](<07_Use_PDFs_in_Custom_LLM.md>) · section 6/8 of [Use Custom LLM to create an AI agent for text (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to create a specialized LLM for custom text generation using Custom LLM.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, only agent authors and workspace admins have permissions to the agent. To allow other users to edit or query your agent, you need to explicitly grant them permission.

To manage permissions on your agent:

1. Open your agent on the **Agents** page.
2. At the top, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu.
3. Click **Manage permissions**.
4. In the **Permission Settings** window, select the user, group, or service principal.
5. Select the permission to grant:
   - **Can Manage**: Allows managing the agent, including setting permissions, editing the agent configuration, and improving its quality.
   - **Can Query**: Allows querying the agent endpoint in [AI Playground](<../ai_playground.md>) and through the API. Users with only this permission cannot view or edit the agent on the Agents page.
6. Click **Add**.
7. Click **Save**.

Note

For agent endpoints created **before September 16, 2025**, you can grant **Can Query** permissions to the endpoint from the **Serving endpoints** page.

## Query the agent endpoint

On the agent page, click **![Model serving icon.](<../../_media/cloudmodelicon_467e16_1b6d44.svg>) See Agent status** in the upper-right to get your deployed agent endpoint and see endpoint details.

There are multiple ways to query the created agent endpoint. Use the code examples provided in AI Playground as a starting point:

1. On the agent page, click **Use**.
2. Click **Open in playground**.
3. From Playground, click **Get code**.
4. Choose how you want to use the endpoint:
   - Select **Apply on data** to create a SQL query that applies the agent to a specific table column.
   - Select **Curl API** for a code example to query the endpoint using curl.
   - Select **Python API** for a code example to interact with the endpoint using Python.
