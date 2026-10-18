---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/skill_reference/04_Find_a_skill"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Skills API and SDK reference - Find a skill

[← Create a skill](<03_Create_a_skill.md>) · [Grant access →](<05_Grant_access.md>) · section 4/7 of [Skills API and SDK reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Create, upload, finalize, discover, share, update, and delete Unity Catalog skills with the REST API, the Databricks CLI, and the Databricks SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

List the skills you can access in a schema, then get a skill's metadata by its resource name.

### REST API

```bash
databricks api get "/api/2.1/unity-catalog/skills?parent=schemas/main.default"

databricks api get "/api/2.1/unity-catalog/skills/main.default.my_skill"
```

When the list response includes `next_page_token`, pass it as `page_token` in the next request. Continue until `next_page_token` is absent or empty.

### CLI

```bash
databricks ai-gateway list-skills schemas/main.default

databricks ai-gateway get-skill skills/main.default.my_skill
```

### Python SDK

```python
for skill in w.ai_gateway.list_skills(parent="schemas/main.default"):
    print(skill.name)

skill = w.ai_gateway.get_skill(name="skills/main.default.my_skill")
```

The CLI and Python iterator handle pagination for you.
