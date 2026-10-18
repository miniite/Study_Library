---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/set_up_workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/set-up-workspace"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up Lakewatch for your workspace

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/set-up-workspace)

<!-- explainer:start -->
> **From Microsoft Learn** - Set up Lakewatch for your workspace: a guided first-run flow creates your Lakewatch environment and folders in Unity Catalog and grants access so your team can start.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/set-up-workspace](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/set-up-workspace); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

The first time you open Lakewatch, a guided **Welcome to Lakewatch** flow sets it up in Unity Catalog. It creates a Lakewatch [environment](<access_control_model.md#environments-and-folders>) (a catalog registered with Lakewatch) and the [folders](<access_control_model.md#environments-and-folders>) (schemas) that hold your datasources and detection rules, then grants access so your team can start using it. You can adjust access and move to least-privilege permissions later. See [Set up Lakewatch access control](<set_up_access_control.md>).

Note

Before you can complete setup, your workspace must meet the Lakewatch [prerequisites](<prerequisites.md>), including Unity Catalog and serverless compute.

## When you see the setup screen

You see the **Welcome to Lakewatch** screen when you open Lakewatch and no one in your workspace has set up an environment yet. A Lakewatch environment is required, so there's no way to skip setup: the screen appears every time you sign in until someone completes it. After setup is complete, you go straight to Lakewatch.

## Complete setup

Under **Get started with Lakewatch**, choose how much to configure, then select **Create**. Completing setup requires permission to create a new catalog, or the `MANAGE` and `CREATE SCHEMA` privileges on an existing catalog you choose.

- **Recommended configuration**: Lakewatch creates a new catalog named `lakewatch`, adds the default folders (`datasources` for datasources and `detection` for detection rules), and grants everyone in the workspace permission to administer the environment and collaborate in it. Use this to get started quickly; you can adjust access and move to production-grade permissions whenever you're ready.
- **Custom configuration**: You control the setup. Create a new catalog or register an existing one, rename the datasource and detection folders, and set who gets access (the permissions on each folder and the catalog-level Lakewatch administrators). For an existing catalog, you can also choose whether to reconfigure its workspace binding. Use this to match an existing Unity Catalog structure or to restrict access from the start.

When you select **Create**, Lakewatch creates the catalog and schemas as needed, registers them as your environment and folders, applies the grants, and opens the Lakewatch overview page.

For the privileges that control what users can do with Lakewatch resources, see [Roles and capabilities](<role_capability_matrix.md>).

## Next steps

- [Configure Lakewatch settings](<workspace_config.md>) for the catalog.
- [Set up a detection warehouse](<detection_warehouse.md>) to run scheduled detections.
- For least-privilege, team-based access, [set up access control](<set_up_access_control.md>).
- Walk through the full workflow in the [end-to-end walkthrough](<quickstart_guide.md>).
