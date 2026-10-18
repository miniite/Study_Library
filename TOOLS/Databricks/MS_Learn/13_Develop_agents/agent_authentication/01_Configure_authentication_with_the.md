---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_authentication/01_Configure_authentication_with_the"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication for agents - Configure authentication with the workspace UI or Declarative Automation Bundles

[← overview](<_index.md>) · [App authorization →](<02_App_authorization.md>) · section 1/5 of [Authentication for agents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Configure app authorization and user authorization for agents deployed on Databricks Apps, including service principals and OBO scopes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can configure all authentication settings in two ways:

- **Workspace UI**: Edit the app and manage resources and scopes from the **Configure** step. Recommended when you're iterating on a single app in the workspace.
- **[Declarative Automation Bundles](<../../23_Developers/bundles_ac2b9f.md>)**: Declare resources, scopes, and environment variables in a `databricks.yml` file and deploy with `databricks bundle deploy`. Recommended when you want Git-based versioning, CI/CD, or to ship the same agent across workspaces. All [agent templates](https://github.com/databricks/app-templates) ship with a `databricks.yml`.

Both paths produce the same runtime configuration. The rest of this page shows each instruction in both forms so you can select one and stay consistent within your project.

To add a resource to the app through either path, you must have `Can Manage` permission on both the resource and the app.

For the full bundle reference, see [app resource](<../../23_Developers/resources/_index.md>) and [app.resources](<../../23_Developers/resources/_index.md>). For an end-to-end bundle walkthrough, see [Manage Databricks apps using Declarative Automation Bundles](<../../23_Developers/apps_tutorial/_index.md>).
