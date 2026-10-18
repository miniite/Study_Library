---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/knowledge_assistant/04_Step_2_Test_your_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Knowledge Assistant to create a high-quality chatbot over your documents - Step 2: Test your agent

[← Step 1: Configure your agent](<03_Step_1_Configure_your_agent.md>) · [Step 3: Improve quality →](<05_Step_3_Improve_quality.md>) · section 4/9 of [Use Knowledge Assistant to create a high-quality chatbot over your documents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Learn how to create a custom AI chatbot on your documents using Knowledge Assistant.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After your agent has finished building, test it out by chatting with it. The agent should respond with citations for questions related to its knowledge sources.

1. Start chatting with your agent directly in the **Build** tab.
2. (Optional) You can also click **Open in Playground** to chat with it in [AI Playground](<../ai_playground.md>).
3. Enter a question for your agent.
4. Evaluate its response:
   1. Click **View thoughts** to see how your agent approached responding to the question.
   2. Click **View trace** to see the full trace. You can [add labels to traces](<../dev_annotations/_index.md>) in the UI to track quality assessments during the development process.
   3. Click **View sources** to see what files the agent cites as references. This opens a side panel with a list of sources for you to review.

If you're satisfied with your agent's performance, continue using the agent as-is.
