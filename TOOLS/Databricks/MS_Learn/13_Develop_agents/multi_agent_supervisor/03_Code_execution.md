---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/multi_agent_supervisor/03_Code_execution"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Supervisor Agent to create a coordinated multi-agent system (legacy) - Code execution

[← Requirements](<02_Requirements.md>) · [Step 1: Configure your supervisor →](<04_Step_1_Configure_your_supervisor.md>) · section 3/8 of [Use Supervisor Agent to create a coordinated multi-agent system (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to create a supervisor agent to orchestrate a multi-agent system using Supervisor Agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Every supervisor includes a code execution tool by default. When a request needs computation, the supervisor runs model-generated code in a sandboxed serverless compute session to analyze data, transform files, or run calculations. It supports Python (default), SQL, and shell commands. The supervisor writes and runs the code itself when needed, so you don't enable, configure, or add this tool under **Tools and sub-agents**.

Code execution runs in a locked-down sandbox with:

- **No internet access.** It blocks all outbound network egress regardless of your workspace's network policy, so code running in the sandbox can't reach external endpoints.
- **Scoped Azure Databricks access only.** It has no data access of its own. It has read-only access to the Unity Catalog tables and volumes that you add as tools to the supervisor, subject to the end user's permissions. It can't access workspace files.

## Create a multi-agent supervisor system

Go to ![Agents icon.](<../../_media/usersparkleicon_196f77_22ed8d.svg>) **Agents** in the left navigation pane of your workspace. Click **Create Agent**, and select **Supervisor Agent**.
