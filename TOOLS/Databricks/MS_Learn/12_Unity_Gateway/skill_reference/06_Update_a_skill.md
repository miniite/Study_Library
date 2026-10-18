---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/skill_reference/06_Update_a_skill"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Skills API and SDK reference - Update a skill

[← Grant access](<05_Grant_access.md>) · [Delete a skill →](<07_Delete_a_skill.md>) · section 6/7 of [Skills API and SDK reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Create, upload, finalize, discover, share, update, and delete Unity Catalog skills with the REST API, the Databricks CLI, and the Databricks SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These examples update the skill's comment, the only field you can change. The skill's name can't be changed. To change a skill's contents, [upload](#upload-the-bundle) the new bundle and [finalize](#finalize-the-skill) the skill again.

For a conditional update, first [get the skill](#find-a-skill) and pass its `etag` with the update. The update succeeds only if the skill hasn't changed since that read. URL-encode the `etag` when adding it to a REST query string.

### REST API

```bash
databricks api patch \
  "/api/2.1/unity-catalog/skills/main.default.my_skill?update_mask=comment" \
  --json '{"comment": "Updated: team-shared math helper"}'
```

### CLI

```bash
databricks ai-gateway update-skill skills/main.default.my_skill comment \
  --json '{"comment": "Updated: team-shared math helper"}'
```

### Python SDK

```python
from databricks.sdk.service import catalog as c
from databricks.sdk.common.types.fieldmask import FieldMask

updated = w.ai_gateway.update_skill(
    name="skills/main.default.my_skill",
    update_mask=FieldMask(["comment"]),
    skill=c.Skill(comment="Updated: team-shared math helper"),
)
```

### Go SDK

```go
updated, err := w.AiGateway.UpdateSkill(ctx, catalog.UpdateSkillRequest{
	Name:       "skills/main.default.my_skill",
	UpdateMask: *fieldmask.New([]string{"comment"}),
	Skill:      catalog.Skill{Comment: "Updated: team-shared math helper"},
})
```

### Go Modular SDK

```go
mask, err := types.NewFieldMask[aigateway.Skill]("comment")
updated, err := c.UpdateSkill(ctx, aigateway.UpdateSkillRequest{
	Skill: &aigateway.Skill{
		Name:    ptr("skills/main.default.my_skill"),
		Comment: ptr("Updated: team-shared math helper"),
	},
	UpdateMask: mask,
})
```

### Java SDK

```java
Skill updated =
    w.aiGateway()
        .updateSkill(
            new UpdateSkillRequest()
                .setName("skills/main.default.my_skill")
                .setUpdateMask(FieldMask.newBuilder().addPaths("comment").build())
                .setSkill(new Skill().setComment("Updated: team-shared math helper")));
```

### JS Modular SDK

```typescript
import { skillFieldMask } from '@databricks/sdk-aigateway/v1';

const updated = await client.updateSkill({
  skill: {
    name: 'skills/main.default.my_skill',
    comment: 'Updated: team-shared math helper',
  },
  updateMask: skillFieldMask('comment'),
});
```
