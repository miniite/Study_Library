---
id: "TOOLS/Databricks/MS_Learn/11_Genie/chat/03_Skills"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Chat in Genie One - Skills

[← Create a Genie Agent from a conversation](<02_Create_a_Genie_Agent_from_a_conver.md>) · [Scheduled tasks →](<04_Scheduled_tasks.md>) · section 3/8 of [Chat in Genie One](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Chat in Genie One answers business questions from your Genie Agents, dashboards, queries, metric views, and connected external sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat](https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Skills let you extend chat in Genie One with custom capabilities tailored to your needs. By default, a skill is available only to you, but you can share it with your team. See [Share a skill with your team](#share-skills). Skills are loaded automatically when Genie One determines they are relevant to your request, and you can invoke a skill manually by typing `/` followed by its name.

A skill can include multiple files and sub-folders, up to three folders deep and 50 files or folders per skill. Skills can contain text files only. Images, PDFs, and other binary files are not supported.

Note

For agent skills in Genie Code, see [Extend Genie Code with agent skills](<../skills/_index.md>).

### Create a skill

Tip

Tell Genie One to do this for you:

```
Create a skill that summarizes weekly sales trends for my region.
```

Genie One creates the skill and saves it to your workspace at `/Workspace/Users/{email}/.assistant/skills/`.

### Edit a skill

To edit a skill, ask Genie One to make changes in a conversation, then review the changes in the sidebar. You can also manage a skill from its page:

1. In the left navigation, click **Customizations**, then click **Skills**.
2. Select the skill.
3. From the drop-down menu next to **Share** in the top right, select **Edit with Genie** to change the skill in a conversation, or **Open in workspace editor** to edit its files directly.

To delete a skill, follow the same steps and select **Remove skill** from the drop-down menu.

### Invoke a skill

Genie One automatically loads skills when they are relevant to your request. To invoke a skill, type `/` followed by its name in the chat input.

### Share a skill with your team

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) and requires two previews:

- An account admin must turn on the **Enhanced Unity AI Gateway** preview from the account console [Previews page](<../../25_Administration/manage_previews.md#account>).
- A workspace admin must turn on the **Unity Gateway skills in Genie** preview from the workspace [Previews page](<../../25_Administration/manage_previews.md#workspace>).

You can publish a skill and share it with teammates. Skills are governed by Unity Gateway, so the same catalog and schema privileges that protect your other data control who can publish and use them:

- To publish a skill, you need `USE CATALOG`, `USE SCHEMA`, and `CREATE VOLUME` on the target schema.
- To install and use a shared skill, you need `USE CATALOG`, `USE SCHEMA`, and `READ VOLUME` on the schema that holds it.

For the full privilege model, including the privileges needed to update a published skill, see [Grant access to skills](<../../12_Unity_Gateway/govern_skills.md#grant-access>).

To publish a skill and share it:

1. In the left navigation, click **Customizations**, then click **Skills**.
2. Select the skill, then click **Share**.
3. Under **Publish to**, select a catalog and schema.
4. Add the users, groups, or service principals to share with, and set the general access level.
5. Click **Done**.

### Find and install shared skills

On the customization page, skills that teammates shared with you appear next to your skills. Install a skill to use it in your chats, and uninstall it to stop using it.

You can also browse skills from chat: click **+** in the message composer, then select **Skills** > **Browse skills**.

### Use shared skills in scheduled tasks

Skills you install are available in [scheduled tasks](#scheduled-tasks), including tasks shared with your team, so recurring runs apply the same skills.

### Skill limitations

Uploading files to a skill isn't supported in the Genie One UI. To add files, upload them from Catalog Explorer the same way you would for a volume: click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**, browse to the skill in the catalog and schema you published it to, then upload your files. See [Use Catalog Explorer](<../../06_Data_guides/volume_files/02_Use_Catalog_Explorer.md#use-catalog-explorer>).
