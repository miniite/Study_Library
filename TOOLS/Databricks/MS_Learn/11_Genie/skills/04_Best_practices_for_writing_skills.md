---
id: "TOOLS/Databricks/MS_Learn/11_Genie/skills/04_Best_practices_for_writing_skills"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-code/skills"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extend Genie Code with agent skills - Best practices for writing skills

[← Add skills from another folder](<03_Add_skills_from_another_folder.md>) · [overview ↑](<_index.md>) · section 4/4 of [Extend Genie Code with agent skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Extend Genie Code with custom workspace or user skills that package domain-specific knowledge, code, and workflows in a `.assistant/skills/` directory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-code/skills](https://learn.microsoft.com/en-us/azure/databricks/genie-code/skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow these guidelines to write effective skills:

- Choose the appropriate skill type. Use workspace skills to codify shared standards (such as PII handling, naming conventions, or team-specific templates) so every user gets consistent output. Use user skills for personal preferences and to prototype a skill before promoting it to the workspace.
- Keep skills focused. Skills work best when they focus on a single task or workflow. Narrow scope makes it easier for Genie Code to recognize when a skill applies.
- Use clear names and descriptions. A concise, descriptive name and summary help Genie Code match the right skill to the right request.
- Be explicit and example-driven. Describe workflows step by step and include concrete examples or patterns Genie Code can reuse.
- Avoid unnecessary context. Only include information that is required for the task. Extra detail can make skills harder to apply reliably.
- Iterate over time. Treat skills as living workflows. Small updates based on real usage can significantly improve results.
- Author skills with Genie Code. Use Genie Code to draft and refine skills. Test new or updated skills on representative tasks to find where the agent struggles, then update the instructions to close those gaps.
- Separate guidance from automation. Use markdown to explain intent and best practices, and scripts for repeatable actions. Keeping these concerns distinct makes skills easier to maintain and reuse.
- Version control your skills. Back your skills folder with [Databricks Git folders](<../../23_Developers/repos.md>) to track changes, collaborate with teammates, and roll back when needed. You can keep that folder anywhere in your workspace and register it as an extra skill folder, so you don't have to clone it into `.assistant/skills/`.

## Additional resources

- [Tips to improve Genie Code responses](<../tips.md>): Learn how to manually reference skills in the chat prompt.
- [Agent skills for AI coding assistants](https://learn.microsoft.com/en-us/azure/databricks/agent-skills/): Install skills and plugins for third-party coding agents like Claude Code, Cursor, and GitHub Copilot.
- [Agent Skills best practices](https://agentskills.io/skill-creation/best-practices): Open standard guidance for creating skills.
- [Anthropic Agent Skills best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices): Anthropic's guidance for writing effective Agent Skills.
