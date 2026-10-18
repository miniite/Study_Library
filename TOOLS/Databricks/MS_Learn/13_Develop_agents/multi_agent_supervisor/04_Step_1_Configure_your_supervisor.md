---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/multi_agent_supervisor/04_Step_1_Configure_your_supervisor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Supervisor Agent to create a coordinated multi-agent system (legacy) - Step 1: Configure your supervisor

[← Code execution](<03_Code_execution.md>) · [Step 2: Test your supervisor agent →](<05_Step_2_Test_your_supervisor_agent.md>) · section 4/8 of [Use Supervisor Agent to create a coordinated multi-agent system (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to create a supervisor agent to orchestrate a multi-agent system using Supervisor Agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configure your supervisor and add the agents it will coordinate.

![Supervisor agent configuration page showing the Tools and sub-agents pane on the left.](<../../_media/supervisor_agent_build_a73897_0da612.png>)

1. Under **Tools and sub-agents** in the left side pane, add your tools and subagents. Click on the type of tool/agent you'd like to add, then select from the dropdown that appears. Or, use the search bar to select tools/agents. You can select up to 50 different agents and tools.
2. For better results, provide a description for each tool/sub-agent. Click on the tool/subagent to adjust the description. The supervisor uses the information in the description to help it coordinate agents. Provide as much detail as possible to help improve its task delegation.
3. To manage permissions for each tool/agent, hover over the tool/agent tile and click ![New window icon.](<../../_media/newwindowicon_94a5fe_ccd33b.svg>). This opens that tool/agent in Azure Databricks, and you can configure permissions from there. See [Supported subagents and tools](#subagents) for required end user permissions.

   Note

   If the end user does not have access to any subagents, the supervisor will end the conversation. If the end user has access to some but not all subagents, the supervisor will redirect the conversation away from subagents the user cannot access.
4. (Optional) In the **Instructions** field, specify guidelines for how the supervisor should respond.
5. (Optional) In the **Description** field, provide a summary of what this supervisor does. This description is shown to users and used for search.
