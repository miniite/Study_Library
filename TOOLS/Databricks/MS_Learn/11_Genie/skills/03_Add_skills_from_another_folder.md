---
id: "TOOLS/Databricks/MS_Learn/11_Genie/skills/03_Add_skills_from_another_folder"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-code/skills"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extend Genie Code with agent skills - Add skills from another folder

[← Create a skill](<02_Create_a_skill.md>) · [Best practices for writing skills →](<04_Best_practices_for_writing_skills.md>) · section 3/4 of [Extend Genie Code with agent skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Extend Genie Code with custom workspace or user skills that package domain-specific knowledge, code, and workflows in a `.assistant/skills/` directory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-code/skills](https://learn.microsoft.com/en-us/azure/databricks/genie-code/skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, Genie Code loads skills from the `.assistant/skills/` folders. You can also register additional skill folders, so that skills stored elsewhere in your workspace are available without moving them into `.assistant/skills/`. This is useful when you keep skills in a [Databricks Git folder](<../../23_Developers/repos.md>) next to the project code they relate to.

The folder you register must be a parent folder that contains skill subfolders, the same structure as `.assistant/skills/`. Each skill still needs its own subfolder with a `SKILL.md` file. Don't register a folder that contains a `SKILL.md` file directly.

For example, register `/Users/{username}/my-skills/` when it has the following structure:

```
/Users/{username}/my-skills/
├── etl-checks/
│   └── SKILL.md
└── release-notes/
    └── SKILL.md
```

To register an extra skill folder:

1. In the Genie Code pane, click **![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) Settings** to open the skills settings.
2. In the row for adding a skill, enter a workspace path that starts with `/` (for example, `/Users/{username}/my-skills`), or use the browse button to select a folder. The field accepts either a skill name or a folder path (`Skill name or /path/to/skills/folder`).
3. Click **Add folder**.

Registered folders appear in the skills list next to your default skills, and you can turn each skill on or off with its toggle. Your default `.assistant/skills/` folders remain available. Extra folders are additive.
