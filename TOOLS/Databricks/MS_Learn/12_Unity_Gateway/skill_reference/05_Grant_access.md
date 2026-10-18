---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/skill_reference/05_Grant_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Skills API and SDK reference - Grant access

[← Find a skill](<04_Find_a_skill.md>) · [Update a skill →](<06_Update_a_skill.md>) · section 5/7 of [Skills API and SDK reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Create, upload, finalize, discover, share, update, and delete Unity Catalog skills with the REST API, the Databricks CLI, and the Databricks SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These examples grant `READ VOLUME` on the skill, which lets the principal read the skill and download its bundle. For the other skill privileges, see [Grant access to skills](<../govern_skills.md#grant-access>).

### REST API

```bash
databricks api patch \
  "/api/2.1/unity-catalog/permissions/skill/main.default.my_skill" \
  --json '{
    "changes": [
      { "principal": "data-team", "add": ["READ_VOLUME"] }
    ]
  }'
```

### CLI

Grant `READ VOLUME` with the Databricks CLI:

```bash
databricks grants update skill main.default.my_skill \
  --json '{"changes": [{"principal": "data-team", "add": ["READ_VOLUME"]}]}'
```

### Python SDK

Grant `READ VOLUME` with the [Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>):

```python
from databricks.sdk.service import catalog as c

w.grants.update(
    securable_type="skill",
    full_name="main.default.my_skill",
    changes=[c.PermissionsChange(principal="data-team", add=[c.Privilege.READ_VOLUME])],
)
```

### Go SDK

Grant `READ VOLUME` with the [Databricks SDK for Go](<../../23_Developers/sdk_go/_index.md>):

```go
_, err := w.Grants.Update(ctx, catalog.UpdatePermissions{
	SecurableType: "skill",
	FullName:      "main.default.my_skill",
	Changes: []catalog.PermissionsChange{{
		Principal: "data-team",
		Add:       []catalog.Privilege{catalog.PrivilegeReadVolume},
	}},
})
```

### Java SDK

Grant `READ VOLUME` with the [Databricks SDK for Java](<../../23_Developers/sdk_java/_index.md>):

```java
w.grants()
    .update(
        new UpdatePermissions()
            .setSecurableType("skill")
            .setFullName("main.default.my_skill")
            .setChanges(
                Arrays.asList(
                    new PermissionsChange()
                        .setPrincipal("data-team")
                        .setAdd(Arrays.asList(Privilege.READ_VOLUME)))));
```
