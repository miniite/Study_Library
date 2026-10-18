---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/skill_reference/07_Delete_a_skill"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Skills API and SDK reference - Delete a skill

[← Update a skill](<06_Update_a_skill.md>) · [overview ↑](<_index.md>) · section 7/7 of [Skills API and SDK reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Create, upload, finalize, discover, share, update, and delete Unity Catalog skills with the REST API, the Databricks CLI, and the Databricks SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Deleting a skill removes it and its bundle. Agents can no longer load it.

You can also pass the skill's current `etag` to make deletion conditional on it not having changed since the last read. URL-encode the `etag` in REST query strings.

### REST API

```bash
databricks api delete "/api/2.1/unity-catalog/skills/main.default.my_skill"
```

### CLI

```bash
databricks ai-gateway delete-skill skills/main.default.my_skill
```

### Python SDK

```python
w.ai_gateway.delete_skill(name="skills/main.default.my_skill")
```

### Go SDK

```go
err := w.AiGateway.DeleteSkill(ctx, catalog.DeleteSkillRequest{
	Name: "skills/main.default.my_skill",
})
```

### Go Modular SDK

```go
err := c.DeleteSkill(ctx, aigateway.DeleteSkillRequest{
	Name: ptr("skills/main.default.my_skill"),
})
```

### Java SDK

```java
w.aiGateway().deleteSkill(new DeleteSkillRequest().setName("skills/main.default.my_skill"));
```

### JS Modular SDK

```typescript
await client.deleteSkill({ name: 'skills/main.default.my_skill' });
```

## Additional resources

- [Skills REST API](https://docs.databricks.com/api/ai-gateway/v1/skill)
- [Govern skills](<../govern_skills.md>)
- [Create and share skills](<../create_share_uc_skills.md>)
- [Discover and use skills](<../use_uc_skills.md>)
