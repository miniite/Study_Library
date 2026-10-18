---
id: "TOOLS/Databricks/MS_Learn/11_Genie/skills/02_Create_a_skill"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-code/skills"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extend Genie Code with agent skills - Create a skill

[← What are Genie Code skills?](<01_What_are_Genie_Code_skills.md>) · [Add skills from another folder →](<03_Add_skills_from_another_folder.md>) · section 2/4 of [Extend Genie Code with agent skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Extend Genie Code with custom workspace or user skills that package domain-specific knowledge, code, and workflows in a `.assistant/skills/` directory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-code/skills](https://learn.microsoft.com/en-us/azure/databricks/genie-code/skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, skills are in the `.assistant/skills/` folder. Each skill must have its own folder and a `SKILL.md` file within that folder. The location depends on the skill type:

- **Workspace skills**: `Workspace/.assistant/skills/`
- **User skills**: `/Users/{username}/.assistant/skills/`

To create a new skill:

1. Create a new skills folder at the appropriate path for your skill type.

   After creation, you can quickly access your skills folder in the Genie Code pane. Click **![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) Settings**, then click **![Arrow in icon.](<../../_media/arrowinicon_95a424_ce8070.svg>) Open skills folder**.
2. Create a dedicated folder for your skill inside the skills folder. Each skill must have its own folder. For example:

   ```
   Workspace/.assistant/skills/
   └── ml-workflows/
       └── SKILL.md

   /Users/{username}/.assistant/skills/
   └── personal-workflows/
       └── SKILL.md
   ```
3. Inside your skill folder, create a `SKILL.md` file. This file is required and defines the skill. Skills follow the specifications of [Agent Skills](https://agentskills.io/specification).
4. Add the required frontmatter for your skill:

   ```
   ---
   name: skill-name
   description: A description of what this skill does and when to use it.
   ---
   ```
5. Add the skill instructions in Markdown format after the frontmatter. It's recommended to include the following sections:

   - Step-by-step instructions: Clear procedural guidance
   - Examples: Sample inputs and expected outputs
   - Edge cases: Common variations and exceptions
6. (Optional) For more complex skills, you can provide and reference additional resources:

   - Scripts containing executable code that the agent can run.
   - Files containing additional documentation to reference, such as best practices and templates.

   When referencing other files, use relative paths from the root skill.

   For example, a workspace machine learning workflow skill and a personal workflow skill might have the following structure:

   ```
   Workspace/.assistant/skills/
   ├── ml-workflows/
      ├── SKILL.md                # Workflow overview and best practices
      ├── training-patterns.md    # Standard ML training patterns
      └── scripts/
            └── model-deploy.py   # Model deployment automation

   /Users/{username}/.assistant/skills/
   ├── personal-workflows/
      ├── SKILL.md                # Workflow overview and best practices
      ├── etl-patterns.md         # Personal ETL best practices
      ├── dashboard-templates.md   # Reusable dashboard patterns
      └── scripts/
            └── pipeline-setup.sh   # Environment setup scripts
   ```

Genie Code automatically picks up your skills the next time you use it. You can also `@` mention skills to ensure Genie Code uses them.

When you edit an existing skill, start a new chat to apply your changes. Edits don't take effect in active chats. If a skill still appears stale, such as showing old behavior or an outdated description, hard-refresh the browser tab to clear cached skill metadata.
