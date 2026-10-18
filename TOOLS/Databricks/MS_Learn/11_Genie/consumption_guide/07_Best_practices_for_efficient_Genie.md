---
id: "TOOLS/Databricks/MS_Learn/11_Genie/consumption_guide/07_Best_practices_for_efficient_Genie"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie consumption guide - Best practices for efficient Genie Code usage

[← Budget scope and Genie products](<06_Budget_scope_and_Genie_products.md>) · [Diagnose a cost spike →](<08_Diagnose_a_cost_spike.md>) · section 7/8 of [Genie consumption guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Plan and govern enterprise Genie spend: run a usage discovery period, define persona tiers, and set budgets to prevent surprise costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide](https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie Code is agentic, so how much it consumes depends on how efficiently users work with it. Each turn re-sends the whole chat's context to the model, and an agentic task runs several turns to plan, act, and check its work. Consumption grows with both the length of a chat and the amount of context it carries, so the twentieth message in a chat costs more than the first. The goal is to keep each chat's context relevant to the task at hand.

A useful rule of thumb is to treat Genie Code like a capable new coworker: give it enough context to finish the task on the first try, without having to come back for clarification.

Share the following practices with your users, and reinforce them with workspace [instructions](<../instructions.md>) and [agent skills](<../skills/_index.md>) so Genie Code applies them automatically. Because instructions load with every message, keep them lean.

Tip

Encourage users to lean on the features that don't draw down paid usage. Inline [autocomplete suggestions](<../code_assistant/_index.md>), quick-fix and rename suggestions, and reviewing results that Genie has already generated in a space don't consume the paid allowance. Each user also gets a free monthly allowance that resets on the first of the month. Reserving chat for work that genuinely needs it stretches that allowance further.

### Manage the context window

- **Start a new chat for each task.** This is the most effective lever. A new chat clears the context window, so a fresh task doesn't carry tokens from unrelated work. Keep related work in the same chat so Genie Code retains context and reuses its prompt cache, but start a new chat when you move on. Genie Code automatically summarizes, compacts, and truncates long context, but only a new chat clears it completely.
- **Disable MCP servers you aren't using.** Each connected [MCP server](<../mcp/_index.md>) adds its tools to what Genie Code carries in context. Turn off servers a chat doesn't need.

### Give Genie Code what it needs up front

The less Genie Code has to explore to understand your intent and your data, the less it consumes.

- **Reference assets with `@`.** To work with a specific table, file, or notebook, point to it with `@` instead of asking Genie Code to find it.
- **Be specific about the task and the output.** Describe the task, the level of detail, and the format and length you want in one prompt. Vague prompts trigger broad exploration and follow-up rounds; specific prompts let Genie Code work with minimal reads and a shorter response.
- **Show an example instead of describing one.** A short sample of the output or query you want conveys intent in fewer tokens than a long description.
- **Don't repeat context Genie Code already has.** Genie Code can already see your schema and the current chat, so restating table names or earlier results in each prompt adds tokens without adding information.
- **Document your data.** Add table and column comments in Unity Catalog so Genie Code understands your schema instead of guessing. See [Add AI-generated comments to Unity Catalog objects](<../../06_Data_guides/ai_comments.md>).
- **Provide deterministic shortcuts.** Give Genie Code reliable tools, such as metric views and Unity Catalog functions, for common operations. Use [slash commands](<../code_assistant/02_Genie_Code_command_shortcuts_for_n.md#use-slash-commands-for-prompts>) such as `/findTables` for common prompts that would otherwise take several tokens to phrase.

### Match model effort to the task

Most tasks run well on the default effort level, **Auto**, which optimizes for quality. For simple, well-scoped tasks, set the effort level to **Low** to use a faster, cheaper model.

### Guide long or complex work

- **Work in steps and verify as you go.** Break a large task into smaller ones and confirm each result before continuing, so a wrong turn is caught while it's cheap to fix.
- **Give verification targets.** Include expected output, a sample, or the exact error so Genie Code can check its own work instead of iterating.
- **Course-correct early.** If Genie Code starts to loop, backtrack, or explore too broadly, stop it and add clarification rather than letting it continue.

### Reuse repeated work with skills

For a task a team runs often, such as setting up a standard pipeline, generating a routine report, or running quality checks, capture the work once in a [skill](<../skills/_index.md>) instead of reasoning it out from scratch every time. A skill can include an executable script, so Genie Code recognizes the request, loads the skill, and runs the script rather than planning, generating, and iterating on each run. This turns a multi-turn task into a single low-consumption turn, and a workspace skill spreads the savings across everyone who runs the same task. Good candidates are tasks your team has done several times with a consistent shape.

For more ways to get better, more efficient responses, see [Tips to improve Genie Code responses](<../tips.md>).

Watch for these common consumption drivers:

- **Marathon chats**: Continuing one long chat across many unrelated tasks instead of starting a new chat.
- **Circling without convergence**: An ambiguous or difficult task can cause Genie Code to loop, backtrack, or explore too broadly. When this happens, stop Genie Code and give it clarification.
- **Overly broad exploration**: Asking Genie Code to read hundreds of assets when it only needs a specific folder.
