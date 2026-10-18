---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/multi_agent_supervisor/07_Step_4_Manage_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Supervisor Agent to create a coordinated multi-agent system (legacy) - Step 4: Manage permissions

[← Step 3: Improve the supervisor](<06_Step_3_Improve_the_supervisor.md>) · [Manage supervisor agents using the Databricks SDK →](<08_Manage_supervisor_agents_using_the.md>) · section 7/8 of [Use Supervisor Agent to create a coordinated multi-agent system (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how to create a supervisor agent to orchestrate a multi-agent system using Supervisor Agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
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

## Step 5: Query the agent endpoint

On the agent page, click **Endpoint** to open the agent endpoint and see details.

There are multiple ways to query the created supervisor endpoint. Use the code examples provided in AI Playground as a starting point.

1. Click **Open in playground**.
2. From Playground, click **Get code**.
3. Choose how you want to use the endpoint:
   - Select **Curl API** for a code example to query the endpoint using curl.
   - Select **Python API** for a code example to interact with the endpoint using Python.
