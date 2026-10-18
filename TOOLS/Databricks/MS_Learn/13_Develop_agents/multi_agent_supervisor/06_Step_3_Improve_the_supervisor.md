---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/multi_agent_supervisor/06_Step_3_Improve_the_supervisor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Supervisor Agent to create a coordinated multi-agent system (legacy) - Step 3: Improve the supervisor

[← Step 2: Test your supervisor agent](<05_Step_2_Test_your_supervisor_agent.md>) · [Step 4: Manage permissions →](<07_Step_4_Manage_permissions.md>) · section 6/8 of [Use Supervisor Agent to create a coordinated multi-agent system (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to create a supervisor agent to orchestrate a multi-agent system using Supervisor Agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Supervisor Agent can adjust the supervisor's behavior based on natural language feedback. Gather feedback from experts through the configuration page to improve your supervisor's coordination quality. Collecting labeled data for your supervisor can improve its performance. Supervisor Agent will retrain and optimize the supervisor from the new data.

In the **Examples** tab, add questions and task scenarios for the supervisor.

1. Add questions to label:

   1. Click **+ Add** to add a question.
   2. In the **Add a question** modal, enter your question.
   3. Click **Add**. The question should appear in the UI.
   4. Repeat until you’ve added all the questions you want to evaluate.
   5. To delete a question, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>), then **Delete**.
2. After you've finished adding your questions, you can share the agent with others to review to help you build a high-quality labeled dataset. Share a link to your Supervisor Agent configuration page to gather feedback from experts.
3. Ensure the experts have access to the supervisor agent and the appropriate subagents:

   1. In the upper right-hand corner, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) to [manage permissions](#permissions). Grant the experts CAN\_MANAGE permissions so they can access the agent and provide feedback.
   2. Ensure the SME has access to each subagent. See [Supported subagents and tools](#subagents) for the required permissions per subagent type.

   If the SME does not have access to any subagents, the supervisor will end the conversation. If the end user has access to some but not all subagents, the supervisor will redirect the conversation away from subagents the user cannot access.
4. To label data, click on a question and add **Guidelines** in the panel that appears. Guidelines apply right after they are saved.
5. Test the agent again in the configuration page or AI Playground to see its improved performance. If needed, add more questions and guidelines to continue improving the behavior.
