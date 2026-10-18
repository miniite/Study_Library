---
id: "TOOLS/Databricks/MS_Learn/11_Genie/chat/02_Create_a_Genie_Agent_from_a_conver"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Chat in Genie One - Create a Genie Agent from a conversation

[← How chat works](<01_How_chat_works.md>) · [Skills →](<03_Skills.md>) · section 2/8 of [Chat in Genie One](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Chat in Genie One answers business questions from your Genie Agents, dashboards, queries, metric views, and connected external sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat](https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can turn the context from a chat conversation into a reusable Genie Agent. This is helpful when a conversation builds up context that you want to save and apply to future questions, such as a sales KPI analysis, business report formatting guidance, or other domain-specific instructions.

Note

To create a Genie Agent from Genie One, you must have the **Workspace access** or **Databricks SQL access** entitlement. Users with only **Consumer access** and account users without workspace membership can't create Genie Agents from Genie One. See [Manage entitlements](<../../26_Security_compliance/entitlements.md>).

### Create an agent

You can create a Genie Agent from a conversation in two ways:

- Ask Genie One to save the conversation's context as an agent.
- Click the overflow menu (**•••**) under an answer, then click **Create Agent**.

![The overflow menu under a Genie One answer, showing the Create Agent option.](<../../_media/create_agent_from_chat_d4a937_2050b3.png>)

To create an agent in a conversation, tell Genie One what you want the agent to capture:

Tip

```
Save this sales KPI analysis as an agent so I can reuse it.
```

After Genie One creates the agent, you can open it in your workspace to fine-tune its context, instructions, and data assets. To learn more about Genie Agents, see [Genie Agents](<../genie_agents.md>).

### Edit an agent

You can ask Genie One to change an agent's context in a conversation. For example, you can add tables or change an agent's instructions in natural language.

Tip

```
Add the sales.forecast table to my sales KPI agent.
```

![Genie One updating a Genie Agent's context in a conversation, showing the changes it made.](<../../_media/edit_agent_context_83661b_940713.png>)

### Delete an agent

You can ask Genie One to delete an agent in a conversation. Genie One asks you to confirm before it deletes the agent.

Tip

```
Delete my sales KPI agent.
```

![The confirmation prompt that Genie One shows before it deletes a Genie Agent.](<../../_media/delete_agent_236017_d5f486.png>)

## Genie Ontology

Genie One uses Genie Ontology, the unified context layer that gives Genie a business-aware map of your organization. It combines modeled context you govern in Unity Catalog semantics, such as metric views, domains, and Pages, with context Genie infers automatically from your assets and usage. Genie One and Genie Code search the same ontology, so context you curate once applies to both surfaces.

To see which knowledge sources Genie One used to answer your question, click the ![Snippet icon.](<../../_media/snippeticon_8f16b4_a0920c.svg>) citation icons in a response.

For a full description of Genie Ontology, including inferred context, authority scoring, and permission gating, see [Genie Ontology](<../genie_ontology.md>).

## Add workspace instructions for chat

Workspace admins can add custom instructions that apply to every chat conversation in the workspace. Instructions can include information about your organization's data conventions, preferred terminology, or guidelines for how chat should respond.

To add workspace instructions, create a Markdown file at the following path in your workspace:

```
/Workspace/.genie_workspace_instructions.md
```

Instructions must be under 20,000 characters. Chat reads this file automatically with no additional configuration required. Instructions apply to chat only and do not affect Genie Agents or Genie Code.

For best practices on adding custom instructions, see [Best practices for Genie Code instructions](<../instructions.md#limits>).
