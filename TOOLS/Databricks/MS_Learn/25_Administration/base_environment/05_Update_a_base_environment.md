---
id: "TOOLS/Databricks/MS_Learn/25_Administration/base_environment/05_Update_a_base_environment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/base-environment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage workspace base environments - Update a base environment

[← Add a base environment to your workspace](<04_Add_a_base_environment_to_your_wor.md>) · [overview ↑](<_index.md>) · section 5/5 of [Manage workspace base environments](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Configure and manage workspace base environments for serverless compute and for classic compute that manages dependencies with environments in your workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/base-environment](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/base-environment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You might want to edit the base environment file to update version numbers or add or remove dependencies. To change the environment version or dependencies, edit the source YAML file directly.

In the list of base environments, click the YAML file path of the base environment you want to update. This opens up the file in a new tab. You can review or update the file contents there. Changes are saved automatically.

After you make an update to the YAML specification, you must refresh the base environment so notebooks and jobs pick up the latest configuration.

1. Next to the base environment you want to refresh, click the kebab menu icon ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) then select **Refresh**.
2. Click **Confirm**.

New sessions now use the updated base environment. Existing notebook sessions must be restarted to get the updates.

## Limitations

Base environments have the following limitations:

- Base environments in jobs are supported for notebook, Python script, and Python wheel task types only. Other task types are not supported. Support for workspace base environments in jobs is in Beta.
- Lakeflow pipelines do not support base environments.
- Only Python dependencies under the dependencies list are installed at runtime.
- Serverless environment version 1 is not supported. Use version 2 or higher.
- Base environments are available to all workspace users.
- Workspaces are limited to 10 base environments.
