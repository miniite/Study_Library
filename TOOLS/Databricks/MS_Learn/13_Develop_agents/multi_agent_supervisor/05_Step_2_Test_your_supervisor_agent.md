---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/multi_agent_supervisor/05_Step_2_Test_your_supervisor_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Supervisor Agent to create a coordinated multi-agent system (legacy) - Step 2: Test your supervisor agent

[← Step 1: Configure your supervisor](<04_Step_1_Configure_your_supervisor.md>) · [Step 3: Improve the supervisor →](<06_Step_3_Improve_the_supervisor.md>) · section 5/8 of [Use Supervisor Agent to create a coordinated multi-agent system (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to create a supervisor agent to orchestrate a multi-agent system using Supervisor Agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After your supervisor finishes initializing, test it to see how well the supervisor coordinates multiple agents to handle complex tasks. In the right side pane, chat with the agent to evaluate its responses.

1. (Optional) You can also test the agent in [AI Playground](<../ai_playground.md>). Click **Open in Playground**. This opens up AI Playground with your supervisor endpoint connected. If you have AI assistive features enabled, you can enable **AI Judge** and **Synthetic task generation** to help you evaluate your supervisor.
2. Enter a complex question or task for your supervisor.
3. Evaluate its response. Ensure that the supervisor successfully delegates tasks to the right agents.
4. While interacting with the supervisor, you may be prompted to **Add guidelines** to help improve its response. Provide response guidelines and regenerate the response.
5. Based on your agent's responses, adjust the **Description** and **Instructions** fields on the left side panel to improve its configuration.

If you're satisfied with your supervisor's performance, continue using the supervisor as-is.
