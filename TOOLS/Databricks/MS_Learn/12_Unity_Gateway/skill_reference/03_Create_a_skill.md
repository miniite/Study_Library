---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/skill_reference/03_Create_a_skill"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Skills API and SDK reference - Create a skill

[← API operations](<02_API_operations.md>) · [Find a skill →](<04_Find_a_skill.md>) · section 3/7 of [Skills API and SDK reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Create, upload, finalize, discover, share, update, and delete Unity Catalog skills with the REST API, the Databricks CLI, and the Databricks SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Creating a skill takes three steps: create the skill, upload its bundle, then finalize it. Until you finalize a skill, its bundle name and description are empty.

### Step 1: Create the skill

Create the skill in a schema. `comment` is the only field you can set. Azure Databricks derives `name`, `bundle_name`, and `description`.

Replace `main.default.my_skill` and `data-team` with your own values.

#### REST API

Send a `POST` to [/api/2.1/unity-catalog/skills](https://docs.databricks.com/api/ai-gateway/v1/create-skill), passing `parent` and `skill_id` as query parameters:

```bash
databricks api post \
  "/api/2.1/unity-catalog/skills?parent=schemas/main.default&skill_id=my_skill" \
  --json '{"comment": "Team-shared math helper skill"}'
```

#### CLI

Pass the parent schema and skill name, and supply the comment with `--json`:

```bash
databricks ai-gateway create-skill schemas/main.default my_skill \
  --json '{"comment": "Team-shared math helper skill"}'
```

#### Python SDK

Create and manage a skill with the [Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>):

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service import catalog as c

w = WorkspaceClient()

skill = w.ai_gateway.create_skill(
    parent="schemas/main.default",
    skill_id="my_skill",
    skill=c.Skill(comment="Team-shared math helper skill"),
)
```

#### Go SDK

Create and manage a skill with the [Databricks SDK for Go](<../../23_Developers/sdk_go/_index.md>):

```go
skill, err := w.AiGateway.CreateSkill(ctx, catalog.CreateSkillRequest{
	Parent:  "schemas/main.default",
	SkillId: "my_skill",
	Skill:   catalog.Skill{Comment: "Team-shared math helper skill"},
})
```

#### Go Modular SDK

Create and manage a skill with the [Go Modular SDK](https://pkg.go.dev/github.com/databricks/sdk-go/aigateway). Optional fields are pointers, so the example uses a one-line helper, `func ptr[T any](v T) *T { return &v }`.

```go
skill, err := c.CreateSkill(ctx, aigateway.CreateSkillRequest{
	Parent:  ptr("schemas/main.default"),
	SkillId: ptr("my_skill"),
	Skill:   &aigateway.Skill{Comment: ptr("Team-shared math helper skill")},
})
```

#### Java SDK

Create and manage a skill with the [Databricks SDK for Java](<../../23_Developers/sdk_java/_index.md>):

```java
Skill skill =
    w.aiGateway()
        .createSkill(
            new CreateSkillRequest()
                .setParent("schemas/main.default")
                .setSkillId("my_skill")
                .setSkill(new Skill().setComment("Team-shared math helper skill")));
```

#### JS Modular SDK

Create and manage a skill with the [JavaScript SDK](https://www.npmjs.com/package/@databricks/sdk-aigateway):

```typescript
const created = await client.createSkill({
  parent: 'schemas/main.default',
  skillId: 'my_skill',
  skill: { comment: 'Team-shared math helper skill' },
});
```

### Step 2: Upload the bundle

Upload `SKILL.md`, and any supporting files, to the skill's storage path, `/Skills/<catalog>/<schema>/<skill>/`, through the Files API. `SKILL.md` must start with YAML frontmatter that sets `name` and `description`. Save this example as `SKILL.md`:

```markdown
---
name: my-skill
description: A team-shared skill that helps with basic math.
---

# My Skill

Step-by-step guidance the agent follows when this skill is loaded.
```

#### REST API

Send a `PUT` to the [Files API](https://docs.databricks.com/api/workspace/files/upload). Set `DATABRICKS_HOST` to your workspace URL, such as `https://my-workspace.cloud.databricks.com`, and `DATABRICKS_TOKEN` to a token. This example passes the token to `curl` on standard input so it doesn't appear in the process list:

```bash
curl --request PUT --config - --data-binary @SKILL.md \
  --header "Content-Type: application/octet-stream" \
  "${DATABRICKS_HOST}/api/2.0/fs/files/Skills/main/default/my_skill/SKILL.md?overwrite=true" \
  <<< "header = \"Authorization: Bearer ${DATABRICKS_TOKEN}\""
```

#### CLI

Create the skill's folder, then copy the file into it:

```bash
databricks fs mkdir dbfs:/Skills/main/default/my_skill
databricks fs cp SKILL.md dbfs:/Skills/main/default/my_skill/SKILL.md --overwrite
```

#### Python SDK

```python
with open("SKILL.md", "rb") as f:
    w.files.upload("/Skills/main/default/my_skill/SKILL.md", f, overwrite=True)
```

#### Go SDK

```go
f, err := os.Open("SKILL.md")
if err != nil {
	return err
}
defer f.Close()

err = w.Files.Upload(ctx, files.UploadRequest{
	FilePath:  "/Skills/main/default/my_skill/SKILL.md",
	Contents:  f,
	Overwrite: true,
})
```

#### Go Modular SDK

The Go Modular SDK doesn't include the Files API. Upload with the [Files SDK for Go](https://pkg.go.dev/github.com/databricks/sdk-go/files) instead:

```go
fc, err := files.NewClient(ctx)
if err != nil {
	return err
}

f, err := os.Open("SKILL.md")
if err != nil {
	return err
}
defer f.Close()

_, err = fc.Upload(ctx, "/Skills/main/default/my_skill/SKILL.md", f, files.WithOverwrite(true))
```

#### Java SDK

```java
try (InputStream contents = Files.newInputStream(Paths.get("SKILL.md"))) {
  w.files()
      .upload(
          new UploadRequest()
              .setFilePath("/Skills/main/default/my_skill/SKILL.md")
              .setOverwrite(true)
              .setContents(contents));
}
```

#### JS Modular SDK

The JavaScript Modular SDK doesn't include the Files API, so this example calls the REST endpoint directly. It reads the workspace URL, such as `https://my-workspace.cloud.databricks.com`, and a token from the `DATABRICKS_HOST` and `DATABRICKS_TOKEN` environment variables:

```typescript
import { readFile } from 'node:fs/promises';

const response = await fetch(
  `${process.env.DATABRICKS_HOST}/api/2.0/fs/files/Skills/main/default/my_skill/SKILL.md?overwrite=true`,
  {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/octet-stream',
      Authorization: `Bearer ${process.env.DATABRICKS_TOKEN}`,
    },
    body: await readFile('SKILL.md'),
  },
);
if (!response.ok) {
  throw new Error(`Upload failed: ${response.status} ${response.statusText}`);
}
```

### Step 3: Finalize the skill

Finalizing reads and validates `SKILL.md`, then sets the skill's `bundle_name` and `description` from its frontmatter. If you change the bundle later, finalize again.

#### REST API

```bash
databricks api post "/api/2.1/unity-catalog/skills/main.default.my_skill/finalize" --json '{}'
```

#### CLI

```bash
databricks ai-gateway finalize-skill skills/main.default.my_skill
```

#### Python SDK

```python
finalized = w.ai_gateway.finalize_skill(name="skills/main.default.my_skill")
print(finalized.bundle_name, finalized.description)
```

#### Go SDK

```go
finalized, err := w.AiGateway.FinalizeSkill(ctx, catalog.FinalizeSkillRequest{
	Name: "skills/main.default.my_skill",
})
```

#### Go Modular SDK

```go
finalized, err := c.FinalizeSkill(ctx, aigateway.FinalizeSkillRequest{
	Name: ptr("skills/main.default.my_skill"),
})
```

#### Java SDK

```java
Skill finalized =
    w.aiGateway().finalizeSkill(new FinalizeSkillRequest().setName("skills/main.default.my_skill"));
```

#### JS Modular SDK

```typescript
const finalized = await client.finalizeSkill({ name: 'skills/main.default.my_skill' });
```
