---
id: "TOOLS/Databricks/MS_Learn/11_Genie/skills/01_What_are_Genie_Code_skills"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-code/skills"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extend Genie Code with agent skills - What are Genie Code skills?

[← overview](<_index.md>) · [Create a skill →](<02_Create_a_skill.md>) · section 1/4 of [Extend Genie Code with agent skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Extend Genie Code with custom workspace or user skills that package domain-specific knowledge, code, and workflows in a `.assistant/skills/` directory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-code/skills](https://learn.microsoft.com/en-us/azure/databricks/genie-code/skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create skills to extend Genie Code with specialized capabilities. Skills follow the open standard of [Agent Skills](https://agentskills.io/). Skills package domain-specific knowledge and workflows that Genie Code can load when relevant to perform specific tasks. Skills can include guidance, best practices, reusable code, and executable scripts.

Skills should be tailored for domain-specific tasks. With skills, you can provide greater context (such as scripts, examples, and other resources) for a task than you can with instructions. Unlike [custom instructions](<../instructions.md>), which are applied globally, skills are loaded automatically and only in the relevant context. Genie Code automatically loads skills when relevant, based on your request and the skill’s description. You can also manually invoke skills by `@` mentioning them. This maintains an efficient context window and reduces the need to provide the same context across multiple chats.

There are two types of skills:

- **Workspace skills**: Available to everyone in the workspace. Workspace administrators can create workspace skills and grant others access to the skills folder to add more. Use workspace skills to enforce organization-wide standards, deliver consistent output across users (for example, a PII-handling skill that masks sensitive columns), or serve different teams (for example, pipeline templates for data engineers and model training playbooks for ML platform users).
- **User skills**: Available only to you. Use user skills for personal preferences such as preferred libraries, coding style, or role and background context. User skills are also useful for prototyping a skill before promoting it to the workspace level.
